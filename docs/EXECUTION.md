# Ejecución

Esta guía corresponde a COMPLETA. Para la ejecución sin Workspace, sigue [DEMO local](DEMO.md). Completa [Configuración](CONFIGURATION.md) y empieza en la raíz del proyecto en la misma terminal de PowerShell. Los pasos usan la carpeta generada bajo `.local/`.

## 1. Validar y desplegar el Bundle

```powershell
$RaizProyecto = (Get-Location).Path
$Config = Get-Content .local/completa.json -Raw | ConvertFrom-Json
if (!$SalidaCompleta) { $SalidaCompleta = 'completa' }
Set-Location -LiteralPath (Join-Path $RaizProyecto ".local/$SalidaCompleta") -ErrorAction Stop
databricks bundle validate --strict -t publicacion
if ($LASTEXITCODE -ne 0) { throw 'Falló la validación del Bundle' }
```

El target resuelve el perfil del JSON desde el `databricks.yml` generado. Comprueba el host, el usuario y la ruta que devuelve la validación. La CLI puede intentar crear el directorio de archivos del Bundle si falta. Una vez confirmado el destino, ejecuta el despliegue desde la misma carpeta. [Comandos de Bundles](https://docs.databricks.com/aws/en/dev-tools/cli/bundle-commands)

Para revisar qué archivos se sincronizarían, ejecuta la vista previa después de validar. Debe mostrar el código de los notebooks y el monitor, los módulos, el planificador y el DDL de control. Los CSV se cargan al Volume en el paso siguiente.

```powershell
databricks bundle sync --dry-run --full -t publicacion
if ($LASTEXITCODE -ne 0) { throw 'Falló la vista previa de sincronización' }
```

```powershell
databricks bundle deploy -t publicacion
if ($LASTEXITCODE -ne 0) { throw 'Falló el despliegue del Bundle' }
```

## 2. Primera ingesta COMPLETA

Después de ejecutar el [DDL de aprovisionamiento](CONFIGURATION.md#unity-catalog-y-volumes) en tu Workspace de pruebas, valida los ocho CSV históricos de `data/raw/`. El bloque crea una copia de trabajo privada bajo `.local/`, verifica sus huellas y carga esas copias en un `incoming` vacío del Volume de entrada. Conserva la carpeta `base` para sembrar Drive y recuperar los bytes originales durante el ensayo. [Inventario de entrada](../data/README.md#completa)

```powershell
$Validador = Join-Path $RaizProyecto 'scripts/validar_datos_historicos.py'
$LoteJson = uv run --project $RaizProyecto --locked --no-dev python -B $Validador
if ($LASTEXITCODE -ne 0) { throw 'El lote histórico no pasó la validación local' }
$Lote = ($LoteJson -join "`n") | ConvertFrom-Json -ErrorAction Stop
$Origen = Join-Path $RaizProyecto 'data/raw'
$Ensayo = Join-Path $RaizProyecto ('.local/ensayo-drive-' + [guid]::NewGuid().ToString('N'))
$Base = Join-Path $Ensayo 'base'
New-Item -ItemType Directory -Path $Base -ErrorAction Stop | Out-Null
foreach ($Archivo in $Lote) {
    $Copia = Join-Path $Base $Archivo.archivo
    Copy-Item -LiteralPath (Join-Path $Origen $Archivo.archivo) -Destination $Copia -ErrorAction Stop
    if ((Get-FileHash -LiteralPath $Copia -Algorithm SHA256).Hash -ne $Archivo.sha256) {
        throw "La copia no conserva el SHA-256 de $($Archivo.archivo)"
    }
}
$Incoming = "dbfs:/Volumes/$($Config.catalogo)/$($Config.esquemas.bronze)/$($Config.volumes.data_input)/incoming"
databricks fs mkdir $Incoming --profile $Config.perfil
if ($LASTEXITCODE -ne 0) { throw 'No se pudo preparar incoming' }
foreach ($Archivo in $Lote) {
    $Nombre = $Archivo.archivo
    databricks fs cp (Join-Path $Base $Nombre) "$Incoming/$Nombre" --profile $Config.perfil
    if ($LASTEXITCODE -ne 0) { throw "Falló la carga de $Nombre" }
}
```

Cuando los ocho archivos estén en `incoming`, ejecuta Medallion desde la carpeta generada.

```powershell
databricks bundle run medallion -t publicacion --params accion=ingesta
```

**Resultado esperado:** Medallion ejecuta SETUP, Bronze, Silver y Gold. SETUP inventaría los ocho archivos y acredita que `sha256_origen` y `sha256_lab` coinciden con las huellas locales. Comprueba los eventos y las versiones Delta antes de seguir. [Verificación del ensayo](OPERATIONS.md#verificar-el-ensayo-de-drive)

## 3. Primer sondeo de Drive en modo COMPLETA

Usa un Workspace, catálogo, Volumes y carpetas Drive de pruebas. Mantén el horario del monitor pausado y usa las tres URLs configuradas para el ensayo. Los comandos se ejecutan desde la carpeta generada del Bundle en la misma sesión que la carga inicial. Toda edición de CSV se hace bajo `$Ensayo`. Los movimientos se hacen entre carpetas de Drive. Deja intactos `data/raw/`, `incoming`, las rutas canónicas y las tablas de retiros durante los escenarios de ausencia y restauración.

### Registrar la línea base y sondear sin cambios

En Drive, sube como CSV las siete copias `Data_NCMV_*.csv` de `$Base` a `CREDITOS_HISTORICOS` y `Lista_Ubigeos_INEI.csv` a `CATALOGOS`. Sube cada nombre una sola vez y mantén los archivos en la carpeta directa que les corresponde.

```powershell
databricks bundle run monitor_drive -t publicacion --params modo_drive=simular
```

Cuando la vista previa muestre las ocho acciones `NO_HACER_NADA`, ejecuta dos sondeos para registrar y comprobar la línea base.

```powershell
databricks bundle run monitor_drive -t publicacion --params modo_drive=sincronizar
databricks bundle run monitor_drive -t publicacion --params modo_drive=sincronizar
```

**Resultado esperado:** con las ocho huellas ya publicadas, cada decisión tiene acción `NO_HACER_NADA`. El primer sondeo en `sincronizar` guarda la línea base en auditoría como `SONDEO`. Si es el primer registro de Drive, el estado por archivo puede ser `NUEVO`. El segundo registra `SIN_CAMBIOS / NO_HACER_NADA` y el resumen `SIN_CAMBIOS_VALIDOS`. No se crea lote ni se invoca Medallion. `simular` solo devuelve decisiones y no registra la línea base.

### Incorporar un CSV nuevo

Usa el fixture de alta como noveno archivo del entorno de pruebas. Representa un snapshot aparte y permite evaluar un alta sin duplicar deliberadamente un histórico.

```powershell
$Alta = Join-Path $Ensayo 'Data_NCMV_PRUEBA_NUEVO.csv'
$FixtureAlta = Join-Path $RaizProyecto 'tests/fixtures/Data_NCMV_PRUEBA_NUEVO.csv'
Copy-Item -LiteralPath $FixtureAlta -Destination $Alta -ErrorAction Stop
Get-FileHash -LiteralPath $Alta -Algorithm SHA256
```

Sube `$Alta` una sola vez a `CREDITOS_HISTORICOS`. A continuación, sondea la carpeta.

```powershell
databricks bundle run monitor_drive -t publicacion --params modo_drive=simular
```

**Resultado esperado:** `creditos_comma/Data_NCMV_PRUEBA_NUEVO.csv` aparece como `NUEVO / PREPARAR` y su huella coincide con `Get-FileHash`. Las ocho entradas de base siguen sin candidatos. Aplica y concilia el lote mediante [la secuencia de verificación](#aplicar-y-conciliar-un-lote). En el inventario de SETUP se espera `NUEVO` para el archivo de prueba. Deja el archivo de alta en Drive hasta terminar el ensayo.

### Modificar un CSV conservando su nombre

Para este ensayo, genera una versión de `Data_NCMV_2024.csv` en otra carpeta de trabajo. El bloque cambia solo el valor de `TASA` del primer registro. Conserva el nombre, las cabeceras, el delimitador y el recuento.

```powershell
$NombreCambio = 'Data_NCMV_2024.csv'
$CopiaBase = Join-Path $Base $NombreCambio
$CarpetaCambio = Join-Path $Ensayo 'version-modificada'
New-Item -ItemType Directory -Path $CarpetaCambio -ErrorAction Stop | Out-Null
$CopiaCambio = Join-Path $CarpetaCambio $NombreCambio
@'
import csv
import sys
from decimal import Decimal
from pathlib import Path

base, destino = map(Path, sys.argv[1:])
with base.open(encoding="utf-8", newline="") as original:
    lineas = original.readlines()
posicion = next(csv.reader([lineas[0]], delimiter=";")).index("TASA")
campos = lineas[1].rstrip("\r\n").split(";")
campos[posicion] = str(Decimal(campos[posicion]) + Decimal("0.01"))
terminacion = lineas[1][len(lineas[1].rstrip("\r\n")):]
lineas[1] = ";".join(campos) + terminacion
with destino.open("x", encoding="utf-8", newline="") as salida:
    salida.writelines(lineas)
'@ | uv run --project $RaizProyecto --locked --no-dev python -B - $CopiaBase $CopiaCambio
if ($LASTEXITCODE -ne 0) { throw 'No se pudo generar la versión de ensayo' }
Get-FileHash -LiteralPath $CopiaBase,$CopiaCambio -Algorithm SHA256
```

Comprueba que las dos huellas difieran. En Drive, selecciona el archivo existente de 2024 y usa **Información del archivo → Gestionar versiones → Subir nueva versión** con `$CopiaCambio`. Debe quedar una sola entrada con el mismo nombre en `CREDITOS_HISTORICOS`. [Gestionar versiones en Drive](https://support.google.com/drive/answer/2409045?hl=es)

```powershell
databricks bundle run monitor_drive -t publicacion --params modo_drive=simular
```

**Resultado esperado:** `creditos_semicolon/Data_NCMV_2024.csv` aparece como `MODIFICADO / PREPARAR` con la huella nueva. Aplica y concilia el lote. SETUP debe informar `MODIFICADO` con la huella anterior y la nueva. Silver reemplaza el snapshot conservando el recuento y Gold consume el cambio mediante CDF. [Verificación del ensayo](OPERATIONS.md#verificar-el-ensayo-de-drive)

### Mover temporalmente un archivo fuera del alcance

Una vez conciliado el caso anterior, registra el recuento en Gold del archivo de 2024 con la [consulta de control](OPERATIONS.md#verificar-el-ensayo-de-drive). En Drive, usa **Organizar → Mover** y lleva el archivo de 2024 a una carpeta de ensayo fuera de las carpetas monitoreadas. Mantén el nombre y el contenido. Usa el mismo archivo de Drive al restaurarlo. [Mover archivos en Drive](https://support.google.com/drive/answer/2375091?hl=es)

```powershell
databricks bundle run monitor_drive -t publicacion --params modo_drive=simular
```

Confirma que solo aparece la ausencia prevista y que ninguna acción sea `PREPARAR`. Registra el sondeo.

```powershell
databricks bundle run monitor_drive -t publicacion --params modo_drive=sincronizar
```

**Resultado esperado:** `AUSENTE_EN_DRIVE / REPORTAR` en un listado completo. Si el resto sigue igual, el resumen es `SIN_CAMBIOS_VALIDOS` y el segundo comando guarda un `SONDEO` sin lote ni `ENVIO`. El snapshot, su SHA-256 publicado y el recuento de Gold se conservan. Si el conector falla o no puede completar el listado, investiga ese fallo antes de interpretar una ausencia.

### Restaurar el archivo al alcance monitoreado

Mueve la misma versión y el mismo archivo de Drive de vuelta a `CREDITOS_HISTORICOS`. Mantén el nombre y los bytes de la versión de ensayo. Si necesitas comprobar el contenido, descarga la versión actual a otra carpeta bajo `$Ensayo` y compara su SHA-256 con `$CopiaCambio`.

```powershell
databricks bundle run monitor_drive -t publicacion --params modo_drive=simular
```

Confirma la huella de la versión de ensayo y la acción `NO_HACER_NADA`. Registra el sondeo.

```powershell
databricks bundle run monitor_drive -t publicacion --params modo_drive=sincronizar
```

**Resultado esperado:** tras registrar la ausencia, el archivo puede aparecer como `NUEVO` en la comparación con la última observación. Como su huella sigue publicada, la acción es `NO_HACER_NADA`. El sondeo registra la reaparición sin lanzar Medallion. Confirma que el recuento del snapshot en Gold sea igual al registrado antes del movimiento. Para devolver 2024 a los bytes históricos al finalizar, sube `$CopiaBase` como una nueva versión del mismo archivo y aplica el flujo de modificación y conciliación. Es un reemplazo normal por huella.

### Aplicar y conciliar un lote

Usa esta secuencia después del alta y del cambio de contenido. Antes de confirmar, comprueba en la salida de `simular` que solo el archivo del paso actual tenga acción `PREPARAR` y que su SHA-256 coincida con la copia local. Si aparece `PENDIENTE`, concilia el lote anterior antes de cambiar otra cosa.

```powershell
databricks bundle run monitor_drive -t publicacion --params modo_drive=sincronizar
```

**Resultado esperado:** `ENVIADO` con identificador de lote y `run_id` de Medallion. Espera el resultado de ese Run ID antes de repetir el mismo comando. Mientras la ejecución esté activa, el monitor puede devolver `EN_CURSO`. Cuando termine correctamente, el sondeo en `sincronizar` debe mostrar `conciliacion_anterior.estado = CONCILIADO` con ese lote y Run ID. El monitor invoca Medallion con `accion=ingesta`. La conciliación comprueba la auditoría y la huella publicada en las capas. Si la corrida falla, repara el mismo Run ID mediante el procedimiento de recuperación. [Verificación del ensayo](OPERATIONS.md#verificar-el-ensayo-de-drive) · [Recuperación](OPERATIONS.md#recuperación-de-publicaciones)

## 4. Monitor programado

El YAML fija `0 0 0/6 * * ?` en `America/Lima`, con `PAUSED` y `simular` como valores de distribución. Después de conciliar una sincronización puntual, abre **Jobs & Pipelines** y selecciona el monitor desplegado. En los parámetros del Job, establece el valor predeterminado de `modo_drive` en `sincronizar`. En **Schedules & Triggers**, revisa la zona horaria y reanuda el horario. Si cambias la configuración privada del Bundle para otro entorno, revisa también los valores que aplica su target. Comprueba los parámetros y el estado tras cada despliegue. Una ejecución manual con `--params` se aplica solo a esa ejecución. [Horarios de Lakeflow Jobs](https://docs.databricks.com/aws/en/jobs/triggers)

Como la cola del monitor está desactivada, un sondeo puede omitirse si el anterior sigue activo. Comprueba el historial tras activar el horario. Regenerar el Bundle recupera los valores seguros de la plantilla.
