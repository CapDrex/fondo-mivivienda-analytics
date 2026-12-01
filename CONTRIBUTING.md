# Contribuir

## Preparar el entorno

Sigue la [instalación local](docs/INSTALLATION.md) y trabaja desde la raíz del repositorio. Los cambios de código y documentación pueden revisarse con los fixtures y sin autenticación a Databricks.

```powershell
git switch -c mejora/descripcion-corta
uv sync --locked --python 3.12
```

## Pruebas locales

```powershell
uv run --locked python -B -m unittest discover -s tests -v
```

Las suites de Drive usan los CSV ficticios de `tests/fixtures/drive_sintetico/` y simulan el conector y las llamadas remotas. La integración Delta local se omite si faltan `deltalake` o `pyarrow`. Para incluirla sin cambiar `pyproject.toml` ni `uv.lock`, añade esas dependencias a una ejecución de `uv`. Las versiones siguientes son las usadas en la validación de saneamiento.

La prueba del lote histórico comprueba las huellas, las rutas canónicas, los recuentos y la unicidad de los códigos del maestro UBIGEO. Los escenarios de cambios y reintentos siguen usando fixtures sintéticos. [Datos de entrada](data/README.md)

```powershell
uv run --locked --with deltalake==1.7.0 --with pyarrow==21.0.0 python -B -m unittest discover -s tests -v
```

Si cambias rutas de recursos o referencias a Unity Catalog, actualiza las pruebas de `test_modalidades.py`. Comprueban que la DEMO arranca sin credenciales ni red y que COMPLETA genera referencias coherentes a un Workspace ficticio. Una validación autenticada se realiza en un Workspace aislado y puede crear la ruta de archivos. [Validación del Bundle](docs/EXECUTION.md#1-validar-y-desplegar-el-bundle)

## Convenciones y revisión

1. Mantén los cambios centrados en un comportamiento. Actualiza la guía correspondiente cuando cambien los parámetros o pasos de operación.
2. Conserva los contratos de archivos, la identidad por ruta y SHA-256 y las correlaciones de auditoría. Si cambias una ruta de importación, revisa también la lista de sincronización del Bundle.
3. Usa datos ficticios para regresiones. Conserva los bytes del fixture cuando la prueba dependa de una huella. Limpia salidas de notebooks y revisa el diff por datos y credenciales antes de crear un commit.
4. Describe el problema, el impacto, las pruebas ejecutadas y cualquier pendiente de validación remota en la solicitud de cambios. Identifica los cambios que requieren migración o recuperación antes de aprobarlos.

La documentación vigente está enlazada desde el [README](README.md). Las [decisiones técnicas](docs/DECISIONS.md) explican las garantías que deben conservarse al modificar el pipeline.
