# Artefacto del entorno - Semana 12

## 1. Nombre del proyecto

FincaData Pro - Reportes y respaldos automaticos de produccion rural.

## 2. Problema que resuelve

Automatiza la revision de datos diarios de produccion de leche y maiz, calcula resultados semanales, genera reportes y crea respaldos para evitar perdida de informacion.

## 3. Entrada de datos

El archivo principal de entrada es:

```text
data/produccion_semana.csv
```

Tambien se usaron estos archivos para pruebas:

```text
data/produccion_con_errores.csv
data/produccion_reto.csv
```

## 4. Proceso realizado

El script `src/main.py` lee el CSV, valida los registros, separa datos validos e invalidos, calcula totales y promedios, genera alertas, crea reportes, guarda respaldos y actualiza el dashboard HTML.

## 5. Salidas generadas

El programa genera:

- Reportes TXT y JSON en `outputs/reportes`.
- Respaldos CSV en `outputs/respaldos`.
- Dashboard HTML en `outputs/dashboard/index.html`.
- Logs tecnicos en `outputs/logs`.
- Capturas de evidencia en `evidencias`.

## 6. Como ejecutar

```bash
python src/diagnostico_entorno.py
python src/main.py
python src/main.py --data data/produccion_con_errores.csv
python src/main.py --data data/produccion_reto.csv
```

## 7. Mejora propia

Se agrego una alerta nueva en `src/fincadata/analytics.py`: si un registro tiene menos de 17 animales observados, el sistema muestra una advertencia. Esta mejora ayuda a revisar dias donde el conteo puede estar incompleto o donde hubo menos animales disponibles para la observacion.

## 8. Conclusion

Aprendi a ejecutar un script de Python como artefacto del entorno, interpretar resultados en terminal, validar datos, generar reportes, crear respaldos y documentar el proceso con evidencias.
