# Operación

## Auditoría y reportes

| Evidencia | Qué revisar |
|---|---|
| `creditos_demo_lab.control.inventario_archivos_fuente` | Lote de SETUP, nombre, ruta, huella, clasificación y decisión para cada archivo. |
| `creditos_demo_lab.control.ejecuciones_etl` | Estado de etapa, versiones, lotes Drive y eventos de retiro. La auditoría actual correlaciona el Run ID padre en `detalle.id_ejecucion_job`. |
| `creditos_demo_lab.control.solicitudes_eliminacion` y `control_retiros_snapshot` | Solicitud, evidencia de aprobación, intento, exclusión activa y versiones acreditadas. |
| Historial Delta y salidas de tareas | Evidencia adicional cuando falta la correlación histórica. Consulta el Run ID de cada tarea para sus salidas. |

La tabla anterior usa los nombres de `config/completa.example.json`. Consulta los esquemas físicos del JSON de tu instalación. Ejecuta los scripts desde la carpeta generada del Bundle, donde los nombres coinciden con los Jobs y las tablas de tu Workspace.

```powershell
# Desde la raíz del proyecto
$Config = Get-Content .local/completa.json -Raw | ConvertFrom-Json
$Python = Join-Path (Get-Location).Path '.venv/Scripts/python.exe'
if (!$SalidaCompleta) { $SalidaCompleta = 'completa' }
Set-Location -LiteralPath (Join-Path (Get-Location).Path ".local/$SalidaCompleta") -ErrorAction Stop
$WarehouseId = Read-Host 'ID de tu SQL Warehouse'
```

Los siguientes modos consultan ejecuciones existentes. El informe distingue eventos directos de evidencia reconstruida. Si una capa carece de evidencia, su resultado queda sin verificar.

```powershell
$RunId = Read-Host 'Run ID de Medallion'
& $Python -B scripts/run_retiro.py --ingesta --warehouse-id $WarehouseId
& $Python -B scripts/run_retiro.py --run-id $RunId --warehouse-id $WarehouseId
```

Para investigar una salida vacía o un error de tarea, abre el Run ID padre en Jobs & Pipelines y copia el ID de la tarea correspondiente.

```powershell
$TaskRunId = Read-Host 'Run ID de la tarea'
databricks jobs get-run-output $TaskRunId --profile $Config.perfil
```

## Verificar el ensayo de Drive

Anota el SHA-256 local del archivo del escenario, el Run ID padre del monitor y, cuando el resultado sea `ENVIADO`, el identificador de lote y el `run_id` de Medallion. El monitor devuelve `decisiones` con la ruta canónica, `sha256`, `estado` y `accion`. Para recuperar la salida de una ejecución anterior, consulta la tarea `sondear_drive` del Run ID padre.

```powershell
$MonitorRunId = Read-Host 'Run ID padre del monitor'
$MonitorJson = databricks jobs get-run $MonitorRunId --profile $Config.perfil --output json
if ($LASTEXITCODE -ne 0) { throw 'No se pudo consultar el Run ID del monitor' }
$MonitorRun = ($MonitorJson -join "`n") | ConvertFrom-Json -ErrorAction Stop
$TareaMonitor = $MonitorRun.tasks | Where-Object task_key -eq 'sondear_drive'
if (!$TareaMonitor.run_id) { throw 'La tarea sondear_drive aún no tiene Run ID' }
databricks jobs get-run-output $TareaMonitor.run_id --profile $Config.perfil
```

Para el alta o la modificación conciliada, consulta ese Run ID de Medallion con el modo de reporte de solo lectura desde la carpeta generada del Bundle.

```powershell
$MedallionRunId = Read-Host 'Run ID de Medallion devuelto por el monitor'
& $Python -B scripts/run_retiro.py --run-id $MedallionRunId --warehouse-id $WarehouseId
```

Las consultas siguientes usan el catálogo y los esquemas del JSON de ejemplo. Sustituye `creditos_demo_lab`, `control` y `oro` por los nombres de tu instalación. Ejecuta las consultas en el editor SQL de tu Workspace de pruebas.

```sql
SELECT ts_fin, operacion, estado, detalle
FROM creditos_demo_lab.control.ejecuciones_etl
WHERE notebook = 'SINCRONIZACION_DRIVE'
ORDER BY ts_fin DESC
LIMIT 30;

SELECT ts_evento, id_ejecucion, nombre_archivo, ruta_lab, estado_detectado,
       accion, sha256_origen, sha256_lab, detalle
FROM creditos_demo_lab.control.inventario_archivos_fuente
WHERE nombre_archivo IN ('Data_NCMV_PRUEBA_NUEVO.csv', 'Data_NCMV_2024.csv')
ORDER BY ts_evento DESC
LIMIT 30;

SELECT COUNT(*) AS filas_publicadas
FROM creditos_demo_lab.oro.fact_creditos
WHERE substring_index(_archivo_origen, '/', -1) = 'Data_NCMV_2024.csv';

SELECT ts_fin, operacion, estado, detalle
FROM creditos_demo_lab.control.ejecuciones_etl
WHERE notebook = 'RETIRO_SNAPSHOT'
ORDER BY ts_fin DESC
LIMIT 30;
```

- **Carga inicial.** Consulta el inventario del primer lote omitiendo el filtro por nombre para verificar los ocho archivos. Ambas columnas SHA-256 deben coincidir con `data/SHA256SUMS`. Usa el Run ID de la carga manual para verificar las etapas de Medallion.
- **Alta y modificación.** Cruza los eventos `SONDEO`, `ENVIO`, `PROMOCION_INICIADA`, `PROMOCION_COMPLETA` y `CONCILIADO` por el campo `lote` de `detalle`. El inventario de SETUP acredita las huellas del archivo recibido y del canónico. Para la modificación, compara ambas con la copia nueva y confirma la huella anterior en el detalle del evento o en el inventario previo. El reporte de Medallion permite verificar Bronze, Silver y Gold y sus versiones Delta.
- **Sondeo estable, movimiento y restauración.** Correlaciona cada `SONDEO` con el Run ID padre en `detalle.id_ejecucion_job`. En estos pasos se espera `lote` vacío y ningún `ENVIO` asociado a la ejecución. Durante la ausencia y después de la restauración, la consulta de Gold debe devolver el recuento registrado antes del movimiento. Comprueba también que la última huella del archivo en el inventario siga siendo la publicada antes del movimiento.

El ensayo usa solo `accion=ingesta` en Medallion. Una ausencia se registra como observación de Drive. Los pasos conservan el archivo en una carpeta de ensayo y el snapshot publicado. La última consulta debe devolver cero eventos de retiro en un catálogo nuevo dedicado a este ensayo. Las acciones de la sección de retiros corresponden a un procedimiento separado.

## Control de retiros

Después de una primera ingesta, crea y valida la tabla de solicitudes y luego inicializa el control mediante Medallion. `--validar` revisa el contrato. `--inicializar` puede crear o migrar la tabla.

```powershell
& $Python -B scripts/crear_solicitud_eliminacion.py --inicializar --warehouse-id $WarehouseId
& $Python -B scripts/crear_solicitud_eliminacion.py --validar --warehouse-id $WarehouseId
databricks bundle run medallion -t publicacion --params accion=inicializar_control
databricks bundle run medallion -t publicacion --params accion=pendientes
```

El script de solicitudes, ejecutado sin `--inicializar` ni `--validar`, guía la selección de un CSV canónico y registra una solicitud `PENDIENTE` con su huella. La aprobación verifica la evidencia y conserva `PENDIENTE`. La ejecución reclama la solicitud, activa la exclusión y coordina el retiro lógico. El cierre acredita `COMPLETADA` después de conciliar las tres capas.

```powershell
# Estos comandos registran, aprueban y procesan un retiro autorizado.
& $Python -B scripts/crear_solicitud_eliminacion.py --warehouse-id $WarehouseId
$Solicitud = Read-Host 'UUID de la solicitud revisada'
databricks bundle run medallion -t publicacion --params "accion=aprobar,id_solicitud=$Solicitud"
& $Python -B scripts/run_retiro.py --id-solicitud $Solicitud --warehouse-id $WarehouseId
```

La acción `cancelar` acepta solicitudes `PENDIENTE` o `ERROR` sin plan ni exclusión aplicada. Para un retiro que ya activó la exclusión y quedó sin conciliar, conserva la evidencia y usa `--reanudar` sobre el mismo UUID tras investigar el fallo. Un error posterior a la reclamación puede dejar la solicitud en `EN_PROCESO`.

```powershell
# Elegir la acción según el estado de la solicitud.
databricks bundle run medallion -t publicacion --params "accion=cancelar,id_solicitud=$Solicitud"
& $Python -B scripts/run_retiro.py --id-solicitud $Solicitud --reanudar --warehouse-id $WarehouseId
```

El retiro tiene alcance de snapshot. Conserva los CSV y los checkpoints. Una exclusión activa bloquea la combinación de ruta y SHA-256 retirada. Una huella diferente en la misma ruta vuelve a pasar por las validaciones de publicación. Una ausencia en Drive se informa como `AUSENTE_EN_DRIVE` y conserva el estado publicado.

## Recuperación de publicaciones

1. En la salida de `monitor_drive`, identifica el lote y el Run ID de Medallion. Busca los eventos `SONDEO`, `ENVIO`, `PROMOCION_INICIADA`, `PROMOCION_COMPLETA` o `CONCILIADO` en auditoría.
2. Si Medallion sigue activo, espera su resultado. Si falló, inspecciona y corrige la tarea afectada. Repara la ejecución existente y conserva el identificador de lote. El monitor exige auditoría y huellas conciliadas antes de aceptar la publicación.
3. Si falló una comprobación de integridad, revisa tamaño y SHA-256 de las lecturas del Volume y Files API y el respaldo acreditado. Conserva los objetos de control y los checkpoints. Un reintento puede confirmar la versión ya publicada sin volver a copiarla. [Publicación segura](DECISIONS.md#publicación-y-recuperación-en-el-volume)
4. Ejecuta un sondeo del monitor en `sincronizar` una vez resuelto el fallo. El monitor comprueba el lote pendiente antes de preparar uno nuevo. [Comandos de ejecución](EXECUTION.md#3-primer-sondeo-de-drive-en-modo-completa)

## Errores frecuentes

| Síntoma | Comprobación |
|---|---|
| Perfil ausente o host de marcador | Confirma que autenticación y Bundle apuntan a tu Workspace aislado. [Configuración](CONFIGURATION.md#workspace-y-perfil-cli) |
| `dbutils` no definido | Los notebooks operativos necesitan el runtime remoto de Databricks. Ejecuta la tarea desde su Job. |
| `CONNECTION_NOT_FOUND` | Comprueba que `conexion_drive` coincida con el nombre exacto en Unity Catalog. Revisa permisos del Run as, OAuth y disponibilidad en el Workspace. |
| Publicación base sin conciliar | Revisa evidencias en Bronze y Silver, el maestro INEI y la marca de CDF de Gold. El monitor exige una primera publicación acreditada. |
| `REINGESTA_BLOQUEADA` | Confirma la ruta, huella y solicitud en `control_retiros_snapshot`. Un bloqueo esperado queda registrado como evento de control. |
| Falta historial CDF o evidencia de Silver | Revisa retención, versiones y auditoría. Los widgets `reconstruir_gold` y `reconstruir_evidencia_silver` son controles excepcionales de los notebooks. Evalúa impacto y autorización antes de usarlos. [Reconstrucción de evidencia Silver](DECISIONS.md#reconstrucción-de-evidencia-en-silver) |
