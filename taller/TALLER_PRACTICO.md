# Taller practico - Artefacto del entorno

## Parte 1: exploracion del proyecto

1. Que carpetas principales tiene el proyecto?

   El proyecto tiene las carpetas principales `data`, `docs`, `ejercicios_estudiante`, `outputs`, `scripts`, `src`, `taller` y `tests`.

2. Cual archivo se ejecuta para iniciar el programa?

   El archivo que se ejecuta para iniciar el programa es `src/main.py`.

3. Donde estan los datos de entrada?

   Los datos de entrada estan en la carpeta `data`.

4. Donde se guardan los reportes?

   Los reportes se guardan en `outputs/reportes`.

5. Donde se guardan los respaldos?

   Los respaldos se guardan en `outputs/respaldos`.

## Parte 2: ejecucion

Comando ejecutado:

```bash
python src/main.py
```

1. Que mensaje aparecio en la terminal?

   Aparecio el mensaje `Proceso finalizado` junto con los totales, promedios, cantidad de alertas, problemas de validacion y rutas de los archivos generados.

2. Cuantas alertas se generaron?

   Con el archivo principal `data/produccion_semana.csv` se generaron 3 alertas.

3. Que archivos nuevos aparecieron en `outputs/`?

   Aparecieron reportes TXT y JSON en `outputs/reportes`, respaldos CSV en `outputs/respaldos`, el dashboard `index.html` en `outputs/dashboard` y registros tecnicos en `outputs/logs`.

4. Que informacion muestra el reporte TXT?

   El reporte TXT muestra totales, promedios, dias con mayor y menor produccion, tendencias de leche y maiz, alertas generadas y problemas de validacion.

5. Que utilidad tiene el dashboard?

   El dashboard permite ver los resultados de forma visual desde un archivo HTML. Muestra metricas, barras de produccion, alertas y problemas de validacion.

## Parte 3: validacion de errores

Comando ejecutado:

```bash
python src/main.py --data data/produccion_con_errores.csv
```

1. Que errores o advertencias aparecieron?

   Aparecieron 5 advertencias:

   - Fila 3: dato no numerico en leche.
   - Fila 4: maiz negativo.
   - Fila 5: fecha invalida.
   - Fila 6: leche con valor demasiado alto para la practica.
   - Fila 7: animales escritos como texto en vez de numero.

2. Por que esos datos no son confiables?

   No son confiables porque tienen formatos incorrectos, valores imposibles o datos fuera de rango. Si se usan asi, pueden alterar los calculos y generar conclusiones equivocadas.

3. Que pasaria si generamos decisiones con datos incorrectos?

   Se podrian tomar malas decisiones, como creer que hubo mas o menos produccion de la real, asignar mal recursos o ignorar problemas importantes.

4. Que hace el programa con las filas validas?

   El programa conserva las filas validas y realiza el analisis con esos registros. Las filas con errores se reportan como problemas de validacion.

## Parte 4: creacion propia

Mejora elegida: modificar el sistema de alertas.

Se agrego una nueva alerta en `src/fincadata/analytics.py`. Ahora, si un registro tiene menos de 17 animales observados, el programa muestra una advertencia. Esta mejora ayuda a revisar dias donde el conteo puede estar incompleto o donde hubo menos animales disponibles para la observacion.

La mejora se probo con:

```bash
python src/main.py --data data/produccion_reto.csv
```

Con el archivo del reto se generaron 7 alertas, incluyendo la nueva alerta de pocos animales observados.

## Parte 5: reflexion

1. Que tarea repetitiva automatiza este proyecto?

   Automatiza la revision de datos semanales de produccion rural, el calculo de indicadores, la generacion de reportes, la creacion de respaldos y la actualizacion de un dashboard.

2. Que diferencia hay entre reporte y respaldo?

   Un reporte sirve para comunicar resultados y analizar la informacion. Un respaldo es una copia de seguridad del archivo de datos para evitar perdida de informacion.

3. Por que es importante validar datos?

   Es importante porque permite detectar errores antes de hacer calculos. Si los datos estan mal, las conclusiones y decisiones tambien pueden estar mal.

4. Como podrias usar un proyecto similar en tu comunidad?

   Se podria usar para registrar ventas de una tienda, asistencia a actividades, produccion de cultivos, inventarios o datos de un emprendimiento comunitario.

5. Que aprendiste sobre el uso profesional del entorno de programacion?

   Aprendi a ejecutar scripts desde la terminal, revisar salidas, interpretar errores, validar datos, generar archivos automaticamente y documentar el proceso con evidencias.
