# Datos de entrada y fixtures

## COMPLETA

`data/raw/` incluye siete CSV históricos de Fondo MIVIVIENDA y el catálogo `Lista_Ubigeos_INEI.csv`. Los archivos de créditos conservan sus formatos de fecha y número. [Huellas SHA-256 de los ocho archivos](SHA256SUMS)

| Archivo | Contenido | Delimitador | Filas de datos |
|---|---|---|---:|
| `Data_NCMV_2018.csv` | Colocaciones NCMV de 2018 | Coma | 9 144 |
| `Data_NCMV_2019.csv` | Colocaciones NCMV de 2019 | Coma | 12 224 |
| `Data_NCMV_2020.csv` | Colocaciones NCMV de 2020 | Coma | 8 362 |
| `Data_NCMV_2021.csv` | Colocaciones NCMV de 2021 | Coma | 12 871 |
| `Data_NCMV_2022.csv` | Colocaciones NCMV de 2022 | Coma | 13 507 |
| `Data_NCMV_2023.csv` | Colocaciones NCMV de 2023 | Punto y coma | 11 481 |
| `Data_NCMV_2024.csv` | Colocaciones NCMV de 2024 | Punto y coma | 9 347 |

Los créditos suman 76 936 registros. Sus 14 columnas contienen fechas de desembolso y corte, producto, departamento, provincia, distrito, UBIGEO, institución financiera y tipo, monto del crédito, cuota inicial, plazo, tasa y valor de vivienda.

Silver usa el catálogo UBIGEO como referencia para homologar departamento, provincia y distrito mediante códigos UBIGEO.

### Validación del lote

Valida el lote completo antes de cargarlo al Volume.

```powershell
uv run --locked --no-dev python -B scripts/validar_datos_historicos.py
```

El validador comprueba la presencia, el formato y el SHA-256 de los ocho CSV contra el manifiesto. La DEMO usa su propio fixture sintético.

Carga los ocho CSV en `incoming` del Volume de entrada. SETUP asigna las rutas canónicas `creditos_comma`, `creditos_semicolon` y `ubigeo`. Bronze lee esos tres flujos con checkpoints independientes. [Carga e ingesta inicial](../docs/EXECUTION.md#2-primera-ingesta-completa) · [Arquitectura](../docs/ARCHITECTURE.md)

### Procedencia y licencias

- **CSV históricos de créditos.** Fondo MIVIVIENDA S.A., *Colocaciones de los Créditos Mivivienda*, 2018–2024, publicado en el Portal Nacional de Datos Abiertos del Perú. Los metadatos oficiales indican Open Data Commons Attribution License. Los recursos de 2019 a 2024 coinciden por SHA-256 con las copias de este repositorio. La copia de 2018 tiene una huella distinta. Sus 9 144 filas coinciden al comparar como números los importes y la tasa, que tienen una representación textual diferente. [Conjunto oficial](https://www.datosabiertos.gob.pe/dataset/colocaciones-de-los-cr%C3%A9ditos-mivivienda) · [Metadatos de Fondo MIVIVIENDA](https://www.datosabiertos.gob.pe/sites/default/files/Metadatos_Credito_Mivivienda_1.pdf) · [ODC-By 1.0](https://opendatacommons.org/licenses/by/1-0/)

La [licencia MIT del proyecto](../LICENSE) se limita al código y la documentación originales de Luis Andre Jiménez Castillo.

## DEMO local

`tests/fixtures/drive_sintetico/` contiene ocho CSV ficticios de 24 filas en total. Reproducen el contrato de entrada y la planificación sin Workspace. Los fixtures de alta y modificación permiten probar cambios por ruta y SHA-256. La DEMO lee solo los fixtures de ese directorio. [DEMO local](../docs/DEMO.md)
