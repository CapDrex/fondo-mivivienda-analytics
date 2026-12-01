# Fondo MIVIVIENDA Analytics

Pipeline Medallion en Databricks para integrar CSV de créditos hipotecarios y un maestro geográfico en un modelo dimensional auditable. Admite distintos delimitadores y permite seguir qué versión de cada archivo llegó a Bronze, Silver y Gold.

El proyecto ofrece dos recorridos. **DEMO** valida CSV sintéticos, calcula huellas y simula decisiones localmente sin credenciales. **COMPLETA** usa los ocho CSV de `data/raw/`, que incluyen los siete archivos de créditos de 2018 a 2024 y el catálogo UBIGEO. Silver usa el catálogo como referencia para homologar departamento, provincia y distrito mediante códigos UBIGEO. El Bundle ejecuta Medallion en un Workspace propio y permite sincronizar cambios posteriores desde Google Drive mediante OAuth. [Datos de entrada](data/README.md#completa)

```mermaid
flowchart LR
    D["Google Drive"] --> M["Monitor"]
    M --> V["Unity Catalog Volume"]
    C["Carga inicial autorizada"] --> V
    V --> B["Bronze · Auto Loader y consolidación"]
    B --> S["Silver · snapshots validados"]
    S -->|Delta CDF| G["Gold · hechos y dimensiones"]
```

## Qué incluye

- Clasificación de archivos CSV por cabecera y delimitador, con verificación SHA-256, respaldos y recuperación de publicaciones.
- Ingesta incremental con Auto Loader, reemplazo de snapshots en Delta y propagación a Gold mediante Change Data Feed.
- Auditoría por etapa y lote, conciliación de publicaciones y exclusión de versiones retiradas por ruta canónica y huella.
- Orquestación con dos Lakeflow Jobs y Declarative Automation Bundles. El monitor se distribuye pausado y en modo `simular`.

## Tecnologías y requisitos

Python 3.12, PySpark, Delta Lake, Unity Catalog y Databricks CLI. La DEMO básica usa Python 3.12. Git, VS Code y `uv` facilitan el desarrollo. COMPLETA requiere un Workspace propio con Unity Catalog y cómputo compatible. OAuth de Drive se configura para el monitor, después de preparar la carga inicial. La validación de extremo a extremo en Free Edition sigue pendiente. [Límites de Databricks Free Edition](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations)

## Iniciar la DEMO

Desde la raíz del clon, con Python 3.12 seleccionado en la terminal de VS Code:

```powershell
python -B scripts/demo_local.py
```

La salida muestra ocho CSV sintéticos y las decisiones de publicación inicial y repetida. Las guías de instalación y ejecución cubren el entorno bloqueado con `uv` y el recorrido COMPLETA.

## Guías

| Guía | Qué encontrarás |
|---|---|
| [DEMO local](docs/DEMO.md) | CSV sintéticos, validaciones compartidas y planificación sin Workspace. |
| [Instalación](docs/INSTALLATION.md) | Herramientas, clonado, entorno Python y primer chequeo local. |
| [Configuración](docs/CONFIGURATION.md) | Perfil, Unity Catalog, Volumes, OAuth y opciones de DEMO y COMPLETA. |
| [Ejecución](docs/EXECUTION.md) | Validación, despliegue, primera ingesta histórica y ensayo del monitor en Drive. |
| [Arquitectura](docs/ARCHITECTURE.md) | Flujo, contratos de datos y orquestación. |
| [Decisiones técnicas](docs/DECISIONS.md) | Garantías de publicación, idempotencia y recuperación. |
| [Operación](docs/OPERATIONS.md) | Auditoría, retiros y recuperación ante fallos. |
| [Seguridad](docs/SECURITY.md) | Credenciales, permisos y responsabilidades. |
| [Contribuir](CONTRIBUTING.md) | Pruebas locales y flujo de revisión. |

La [guía de datos](data/README.md) documenta los archivos históricos, su procedencia y los fixtures de DEMO. El [informe de reproducibilidad](docs/informe_reproducibilidad.md) documenta las comprobaciones locales y el estado de la validación remota.

## Licencias

El código y la documentación originales de Luis Andre Jiménez Castillo se distribuyen bajo [MIT](LICENSE).

Los CSV históricos de créditos de 2018 a 2024 se atribuyen a Fondo MIVIVIENDA S.A., que los publica en el Portal Nacional de Datos Abiertos del Perú. [Créditos en el Portal Nacional de Datos Abiertos](https://www.datosabiertos.gob.pe/dataset/colocaciones-de-los-cr%C3%A9ditos-mivivienda)

Databricks Connect se instala por separado y se distribuye bajo la licencia de Databricks. [Databricks Connect](https://pypi.org/project/databricks-connect/)
