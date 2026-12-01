# Configuración

## Modalidades

DEMO trabaja con archivos locales y carece de target. COMPLETA genera una copia privada de [la plantilla Bundle](../databricks.yml), con el target `publicacion` y los dos Jobs en modo de desarrollo.

| | DEMO | COMPLETA |
|---|---|---|
| Entrada | CSV sintéticos de `tests/fixtures/drive_sintetico/`. | Los siete CSV históricos y el maestro UBIGEO de `data/raw/` se cargan primero al Volume. Drive es el origen de los cambios posteriores. |
| Componentes que se ejecutan | Validación y planificación local. [Guía DEMO](DEMO.md) | Medallion y el monitor, primero en `simular`. |
| Recursos externos | Ninguno. | Workspace, catálogo, esquemas y Volumes. SQL Warehouse para aprovisionamiento y reportes. Google Drive con OAuth para el monitor. |

## Preparar COMPLETA

Usa un Workspace propio con Unity Catalog. Desde la raíz, crea tu configuración a partir del ejemplo. Edita el JSON privado antes de continuar.

```powershell
New-Item -ItemType Directory -Path .local -Force | Out-Null
if (!(Test-Path .local/completa.json)) {
    Copy-Item config/completa.example.json .local/completa.json
}
```

| Campo | Qué configurar |
|---|---|
| `workspace_host`, `perfil` | Host HTTPS del Workspace propio y alias CLI. Sustituye el host de marcador. |
| `bundle` | Nombre estable para tu instalación. La ruta remota depende del usuario, el nombre y el target. |
| `catalogo`, `esquemas` | Nombres físicos del catálogo y los cuatro esquemas. Conserva las claves `bronze`, `silver`, `gold` y `auditoria`. Usan minúsculas, números y guiones bajos, con letra inicial. Elige nombres aptos para SQL. |
| `volumes` | Nombres físicos del Volume de entrada y el de checkpoints. Conserva las claves `data_input` y `checkpoints`. |
| `conexion_drive`, `jobs` | Nombre exacto de tu conexión nativa y nombres de presentación de los dos Jobs. Las claves de recursos `medallion` y `monitor_drive` siguen siendo las usadas por la CLI. |

El preparador valida los nombres y genera el Bundle, notebooks, SQL y scripts con los mismos valores. La salida se genera bajo `.local/` y queda ignorada por Git. Los CSV se cargan al Volume directamente desde `data/raw/`. Si la salida ya existe, cambia `$SalidaCompleta` y conserva el nombre del Bundle si deseas mantener la identidad del despliegue.

```powershell
$Config = Get-Content .local/completa.json -Raw | ConvertFrom-Json
$SalidaCompleta = 'completa'
uv run --locked --no-dev python -B scripts/preparar_completa.py --config .local/completa.json --salida $SalidaCompleta
```

## Workspace y perfil CLI

El inicio de sesión es un paso explícito de COMPLETA. La CLI guarda el perfil fuera del repositorio. Usa la misma configuración en los comandos posteriores. [Autenticación de la CLI](https://docs.databricks.com/aws/en/dev-tools/cli/authentication)

```powershell
databricks auth login --host $Config.workspace_host --profile $Config.perfil
databricks current-user me --profile $Config.perfil
```

Confirma la identidad antes de cualquier operación remota. Si usas un archivo de perfiles independiente, configura `DATABRICKS_CONFIG_FILE` con su ruta absoluta en la misma terminal.

## Unity Catalog y Volumes

La salida generada incluye `sql/aprovisionar.sql` con los nombres de tu instalación. Ejecuta ese DDL en tu Workspace con una identidad autorizada para crear el catálogo, los esquemas y los dos Volumes antes de cargar archivos. El despliegue del Bundle sincroniza código y registra Jobs.

| Recurso | Cómo se prepara |
|---|---|
| Catálogo y esquemas | Usa los nombres del JSON. SETUP contiene el mismo DDL idempotente en la copia generada. |
| Volumes administrados | El Volume de entrada recibe los CSV en `incoming`. SETUP prepara las carpetas de clasificación y las rutas de estado del Volume de checkpoints. |
| Tablas de ingesta y auditoría | Las crean o completan los notebooks. El despliegue del Bundle sincroniza código y registra Jobs. |
| Control de retiros | Inicializa las tablas de solicitudes y control si usarás retiros. El script local requiere un SQL Warehouse. Consulta el orden en [Operación](OPERATIONS.md#control-de-retiros). |

## Google Drive y OAuth

1. Crea o selecciona un proyecto de Google Cloud, habilita Google Drive API y configura la pantalla de consentimiento con el alcance `https://www.googleapis.com/auth/drive.readonly`.
2. Crea un cliente OAuth de tipo **Web application**. Registra la URI de redirección formada por el host de tu Workspace y `/login/oauth/google.html`. Si la aplicación externa está en pruebas, autoriza como usuario de prueba la cuenta que concederá el acceso.
3. Abre **Catalog → External locations → Connections** en Databricks. Crea una conexión Google Drive con el nombre exacto de `conexion_drive` en tu JSON. Introduce el ID y secreto del cliente en el asistente y completa **Sign in with Google**.
4. Prepara una raíz `FONDO_MIVIVIENDA_DATA` con `CREDITOS_HISTORICOS` para `Data_NCMV_2018.csv` a `Data_NCMV_2024.csv` y `CATALOGOS` para `Lista_Ubigeos_INEI.csv`. Para empezar con la versión ya cargada al Volume, usa las mismas copias byte por byte de `data/raw/`. El monitor necesita tres URLs con IDs distintos y comprueba la carpeta padre. Las correcciones deben preservar nombre, clasificación y esquema. El monitor acepta UTF-8 y hasta 16 MiB por archivo. [Archivos y formatos](../data/README.md)

La disponibilidad de la conexión depende del Workspace y del cómputo. El conector nativo requiere Unity Catalog, Databricks Runtime 17.3 o posterior según la documentación del conector, y permisos de uso según el modo de acceso. Confirma su disponibilidad efectiva en el cómputo serverless de tu Workspace antes de planificar el piloto de Drive. Revisa [Seguridad](SECURITY.md) antes de conceder acceso. [Requisitos y configuración de Google Drive en Databricks](https://docs.databricks.com/aws/en/ingestion/google-drive)

## Edición y costos

La DEMO requiere solo cómputo local. En Free Edition el cómputo es serverless y está sujeto a cuotas, límites de concurrencia y restricciones de acceso de red. El Warehouse se usa para aprovisionar con SQL y para consultas y retiros. En una edición de pago, revisa el consumo del cómputo SQL y de Jobs, y considera el almacenamiento de respaldos y checkpoints antes de habilitar el horario del monitor. [Límites de Free Edition](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations)

## Parámetros configurables

| Clave | Dónde se usa | Valor distribuido |
|---|---|---|
| `google_drive_folder_url` | Variable del Bundle y parámetro de `monitor_drive`. URL de la raíz. | Vacío |
| `creditos_historicos_folder_url` | Variable y parámetro. URL directa de créditos. | Vacío |
| `catalogos_folder_url` | Variable y parámetro. URL directa de catálogos. | Vacío |
| `modo_drive` | Parámetro del Job. Admite `simular` y `sincronizar`. | `simular` |
| `accion`, `id_solicitud`, `lote_drive` | Parámetros de Medallion. El monitor proporciona `lote_drive` cuando envía una ingesta. | `ingesta`, vacío, vacío |
| `--warehouse-id` | Opción de los scripts de solicitudes y de reportes. | Sin ID fijo |

Si vas a usar el monitor, carga las tres URLs antes de validar y desplegar. Desde la raíz, copia [el ejemplo de variables](../.env.example) a `.env` y reemplaza los valores vacíos por las URLs autorizadas, sin comillas. La CLI reconoce el prefijo `BUNDLE_VAR_` y PowerShell carga los valores en la sesión actual. Los valores de despliegue quedan visibles para quienes puedan consultar la configuración del Job. [Variables de Bundles](https://docs.databricks.com/aws/en/dev-tools/bundles/variables)

```powershell
if (!(Test-Path -LiteralPath .env)) {
    Copy-Item -LiteralPath .env.example -Destination .env
}
# Después de editar .env y guardar las tres URLs:
$Drive = Get-Content -LiteralPath .env -Raw | ConvertFrom-StringData
$env:BUNDLE_VAR_google_drive_folder_url = $Drive.BUNDLE_VAR_google_drive_folder_url
$env:BUNDLE_VAR_creditos_historicos_folder_url = $Drive.BUNDLE_VAR_creditos_historicos_folder_url
$env:BUNDLE_VAR_catalogos_folder_url = $Drive.BUNDLE_VAR_catalogos_folder_url
```
