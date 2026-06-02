# Artefacto del entorno - Semana 12

## 1. Nombre del proyecto

FincaData Pro - Reportes y respaldos automaticos de produccion rural.

## 2. Problema que resuelve

Automatiza una tarea repetitiva: revisar datos diarios de produccion de leche y maiz, calcular resultados semanales, crear reportes y guardar respaldos para evitar perdida de informacion.

## 3. Entrada de datos

El programa usa archivos CSV ubicados en la carpeta `data`.

Archivo principal:

```text
data/produccion_semana.csv
```

Archivos usados para pruebas:

```text
data/produccion_con_errores.csv
data/produccion_reto.csv
```

## 4. Proceso realizado

El script principal es `src/main.py`. Al ejecutarlo, realiza estos pasos:

1. Lee el archivo CSV de entrada.
2. Valida que las fechas, numeros y columnas sean correctas.
3. Separa los registros validos de los registros con errores.
4. Calcula totales y promedios de leche y maiz.
5. Genera alertas cuando hay produccion baja, observaciones importantes o pocos animales observados.
6. Crea reportes en TXT y JSON.
7. Crea un respaldo del archivo de datos.
8. Genera un dashboard HTML.

## 5. Salidas generadas

El programa genera archivos en:

```text
outputs/reportes/
outputs/respaldos/
outputs/dashboard/
outputs/logs/
```

Ejemplos generados:

- `outputs/reportes/reporte_produccion_2026-05-29_08-22-35.txt`
- `outputs/reportes/resumen_produccion_2026-05-29_08-22-35.json`
- `outputs/respaldos/respaldo_produccion_semana_2026-05-29_08-22-35.csv`
- `outputs/dashboard/index.html`

## 6. Como ejecutar

Diagnostico del entorno:

```bash
python src/diagnostico_entorno.py
```

Ejecucion principal:

```bash
python src/main.py
```

Archivo con errores:

```bash
python src/main.py --data data/produccion_con_errores.csv
```

Archivo del reto:

```bash
python src/main.py --data data/produccion_reto.csv
```

## 7. Mejora propia

Se agrego una alerta nueva en `src/fincadata/analytics.py`: si el registro tiene menos de 17 animales observados, el sistema muestra una advertencia. Esta mejora ayuda a revisar dias donde el conteo puede estar incompleto o donde hubo menos animales disponibles para la observacion.

Tambien se agrego una prueba en `tests/test_analytics.py` para comprobar esta alerta.

## 8. Conclusion

Aprendi a ejecutar un script de Python como artefacto del entorno, a interpretar salidas en consola, a validar datos, a generar reportes y a crear respaldos. El proyecto muestra como una solucion sencilla puede apoyar decisiones reales en una finca o comunidad.
