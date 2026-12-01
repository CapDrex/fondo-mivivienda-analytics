# Fase 5. Validación de reproducibilidad

Se creó un repositorio Git temporal con una instantánea de la copia de publicación y se hizo un clon local real con `git clone --no-hardlinks`. El clon inicial tenía 71 archivos versionados y carecía de entorno virtual, estado de Databricks, configuración privada y CSV históricos. Se usaron una instalación nueva de Python y una caché de paquetes inicialmente vacía. Las instalaciones usaron las fuentes públicas de las herramientas y dependencias. Las pruebas y la DEMO se ejecutaron con credenciales de Databricks excluidas del entorno.

## Matriz de resultados

La matriz registra la primera validación de Fase 5. Corresponde a una instantánea anterior a la limpieza final de documentación y utilidades. Los archivos de evidencia están en `.local/fase5/` de la máquina que realizó la prueba. Git ignora ese directorio.

| Prueba | Comando ejecutado | Resultado | Evidencia | Problemas encontrados | Estado |
|---|---|---|---|---|---|
| Clon limpio | `git clone --no-hardlinks --config core.autocrlf=false <origen-local> fondo-mivivienda-analytics` y `git ls-files` | Clon Git local completo, 71 archivos. | `04-clone.log`, `05-tracked.log` | La URL pública queda pendiente de publicación. | **APROBADO** |
| Python | `uv python install 3.12`, luego `uv python install 3.12 --no-bin` | Python 3.12.13 instalado en directorios nuevos. La segunda variante terminó sin advertencias. | `06-python-install.log`, `17-python-sin-alias.log` | La primera variante encontró un alias global existente. Se actualizó la guía para usar `--no-bin`. | **APROBADO** |
| Dependencias y lock | `uv sync --locked --python 3.12`, `uv run --locked python --version`, `uv lock --check` | Entorno nuevo, Python 3.12.13 y lock consistente con 30 paquetes resueltos. | `07-sync.log`, `08-version.log`, `09-lock.log` | No se encontraron dependencias faltantes para la instalación documentada. | **APROBADO** |
| DEMO documentada | `uv sync --locked --no-dev --python 3.12` y `uv run --locked --no-dev python -B scripts/demo_local.py` | Ocho CSV y 24 filas. La primera observación dio `PREPARAR` y la repetición con evidencia simulada dio `NO_HACER_NADA` para todos los archivos. | `10-demo-sync.log`, `11-demo.log` | Ninguno. | **APROBADO** |
| DEMO con Python aislado | `<python 3.12 limpio> -I -B scripts/demo_local.py` | Mismo recuento con configuración de credenciales vacía. La prueba de la DEMO bloquea intentos de red y subprocesos. | `18-demo-python-aislado.log` y `test_modalidades.py` | Cuando el comando global `python` es de otra versión, se usa el recorrido con `uv`. | **APROBADO** |
| Suite básica | `uv run --locked python -B -m unittest discover -s tests -v` | 129 descubiertas, 128 aprobadas y una omitida. | `13-tests-basicos.log` | La integración Delta local requiere el complemento documentado. | **APROBADO** |
| Suite con Delta | `uv run --locked --with deltalake==1.7.0 --with pyarrow==21.0.0 python -B -m unittest discover -s tests -v` | 129 aprobadas, sin omisiones. | `14-tests-delta.log` | Ninguno. | **APROBADO** |
| Estado del clon | `git status --porcelain` | Sin cambios en archivos versionados tras las pruebas. | `15-git-diff.log` | Las mejoras de documentación se aplicaron después a la copia de publicación. | **APROBADO** |
| Preparar y revisar COMPLETA | Llamada local a `preparar_completa.preparar(...)` y `databricks bundle schema --skills-invoked databricks-core,databricks-dabs`. | Se generaron 21 archivos. El esquema, las referencias, el host y el perfil configurados, y los nombres de prueba se comprobaron localmente. El monitor conserva `PAUSED` y `simular`. | `16-bundle-local.json` | El ID del Workspace fue aportado por el operador. Queda pendiente cotejarlo contra el servicio. | **APROBADO** |
| Validación autenticada | `databricks bundle validate --strict -t publicacion --skills-invoked databricks-core,databricks-dabs`, con credenciales vacías y salida de red bloqueada. | Exit 1 al resolver el perfil. El control de salida observó cero solicitudes. | `19-bundle-sin-auth.log` | El perfil previsto aún no existía localmente. Falta autenticarlo en el Workspace aislado. | **PENDIENTE** |
| Permisos, conexión OAuth y recursos | Sin comando remoto. | Pendiente de inspección autenticada. | Procedimiento en la sección siguiente. | Falta verificar identidad, permisos, existencia de recursos y disponibilidad del conector. | **PENDIENTE** |
| Despliegue, Jobs y programación | Sin comando remoto. | Pendiente de autorización para el despliegue y, por separado, para ejecutar Jobs. El horario queda pausado. | Definiciones generadas en `.local/completa/`. | Los recursos previstos siguen sin verificar en el Workspace. | **PENDIENTE** |

Herramientas observadas durante la prueba en Windows: Git 2.45.1, uv 0.12.2 y Databricks CLI 1.27.0. Se comprobó que los archivos operativos locales del proyecto original conservan la huella anterior.

## Recursos previstos para COMPLETA

| Paso | Alcance previsto |
|---|---|
| Autenticación | Perfil privado asociado exclusivamente al host aislado. |
| Validación estricta | Identidad del ejecutor y ruta de archivos del Bundle bajo el usuario autenticado. La CLI puede intentar crear esa ruta si falta. |
| Aprovisionamiento de datos | Un catálogo nuevo, cuatro esquemas y dos Volumes administrados. `sql/aprovisionar.sql` usa los nombres elegidos en el JSON privado. La carga de archivos y la primera ingesta crearían estado y tablas Delta. |
| Despliegue | Código en la ruta de archivos del Bundle y dos Jobs con nombres de prueba. El monitor queda pausado y en simulación. |
| Drive y consultas SQL | Conexión OAuth a carpetas aisladas y autorizadas. Para consultar o probar solicitudes, un SQL Warehouse accesible en el nuevo Workspace. |

## Estado posterior a la verificación de lectura

1. El inicio de sesión interactivo se completó con el perfil aislado. Se cotejaron la identidad, el host y el ID del Workspace con los valores esperados. [Autenticación de Databricks CLI](https://docs.databricks.com/aws/en/dev-tools/cli/authentication)
2. La revisión de solo lectura confirmó acceso a Unity Catalog y un SQL Warehouse serverless visible con permisos de uso. El catálogo, la conexión Drive y los Jobs del proyecto no existían en el Workspace de prueba. Quedan pendientes el aprovisionamiento y la compatibilidad efectiva del conector con el cómputo. [Configuración](CONFIGURATION.md#google-drive-y-oauth)
3. Autorizar la validación estricta si la ruta del Bundle aún debe crearse. La comprobación se realiza desde `.local/completa/` y se verifica la identidad y el destino en la salida. [Validación del Bundle](EXECUTION.md#1-validar-y-desplegar-el-bundle)
4. Autorizar en pasos explícitos el aprovisionamiento y despliegue, y la ejecución de Jobs o uso de cómputo si se quiere validar el flujo completo. La programación permanece pausada.

La DEMO y la reproducibilidad local están acreditadas. COMPLETA se preparó de forma local y queda pendiente de verificación contra el Workspace aislado.

## Verificación local del lote histórico

La primera carga de COMPLETA usa los ocho archivos de `data/raw/`. Se comprobaron sus SHA-256 contra el original, las cabeceras, la clasificación de SETUP y el formato de fechas y números de los créditos. El total es de 76 936 registros de crédito y 1 892 códigos UBIGEO únicos. El cruce local por UBIGEO encontró un registro sin coincidencia. Silver conserva los atributos de origen en ese caso.

La DEMO siguió procesando 24 filas sintéticas y las 132 pruebas con Delta local pasaron. El bloque PowerShell de carga se comprobó con Databricks CLI simulada. Se verificaron el destino y los nombres de las ocho copias. El piloto de ingesta y sincronización en Databricks queda pendiente. [Datos y procedencia](../data/README.md) · [Carga inicial](EXECUTION.md#2-primera-ingesta-completa)
