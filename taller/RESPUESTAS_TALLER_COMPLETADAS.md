# Respuestas del taller practico

## Parte 1: exploracion del proyecto

1. Carpetas principales: `data`, `docs`, `ejercicios_estudiante`, `outputs`, `scripts`, `src`, `taller` y `tests`.
2. El archivo que inicia el programa es `src/main.py`.
3. Los datos de entrada estan en `data`.
4. Los reportes se guardan en `outputs/reportes`.
5. Los respaldos se guardan en `outputs/respaldos`.

## Parte 2: ejecucion

1. En la terminal aparecio el mensaje `Proceso finalizado` con totales, promedios, alertas, rutas de reportes, respaldo y dashboard.
2. Con `data/produccion_semana.csv` se generaron 3 alertas.
3. Aparecieron archivos TXT y JSON en `outputs/reportes`, un CSV de respaldo en `outputs/respaldos`, el dashboard en `outputs/dashboard/index.html` y logs en `outputs/logs`.
4. El reporte TXT muestra totales, promedios, dias con mayor y menor produccion, tendencias, alertas y problemas de validacion.
5. El dashboard sirve para ver visualmente los resultados de produccion, alertas y validaciones desde un archivo HTML.

## Parte 3: validacion de errores

1. Aparecieron 5 advertencias: dato no numerico, maiz negativo, fecha invalida, leche fuera de rango y animales escritos como texto.
2. Esos datos no son confiables porque pueden cambiar los calculos y llevar a conclusiones equivocadas.
3. Si se toman decisiones con datos incorrectos, se pueden asignar mal recursos, interpretar mal la produccion o ignorar problemas reales.
4. El programa descarta las filas invalidas y analiza solo las filas validas.

## Parte 4: creacion propia

Elegi modificar el sistema de alertas. Agregue una alerta cuando hay menos de 17 animales observados. El cambio se hizo porque un conteo bajo puede indicar que el registro del dia no representa correctamente la produccion de la finca.

Con `data/produccion_reto.csv`, el programa genero 7 alertas, incluyendo la nueva alerta de pocos animales observados.

## Parte 5: reflexion

1. Automatiza la revision semanal de datos de produccion, generacion de reportes, respaldos y dashboard.
2. Un reporte comunica resultados; un respaldo protege una copia del archivo de datos.
3. Validar datos es importante para evitar calculos incorrectos y decisiones equivocadas.
4. Un proyecto similar podria usarse en una tienda, cultivo, emprendimiento, inventario comunitario o control de asistencia.
5. Aprendi a usar el entorno de programacion de forma mas profesional: ejecutar scripts, revisar salidas, validar datos, generar archivos y documentar evidencias.
