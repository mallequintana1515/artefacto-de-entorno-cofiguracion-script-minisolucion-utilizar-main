# Bitacora tecnica - Actividad 3

## 1. Datos generales

- Nombre: Yesica Mayerli y Doralba
- Grupo: Equipo 1
- Fecha: 2026-05-29
- Actividad: Semana 12 - Artefacto del entorno, scripts, respaldos y reportes
- Integrantes, si aplica: Yesica, Mayerli y Doralba

## 2. Objetivo de la practica

El objetivo de la practica fue ejecutar y comprender un script de Python que automatiza tareas repetitivas de una finca: leer datos de produccion desde un archivo CSV, validar errores, calcular indicadores, crear reportes, generar respaldos y producir un dashboard HTML.

## 3. Comandos ejecutados

```bash
python src/diagnostico_entorno.py
python src/main.py
python src/main.py --data data/produccion_con_errores.csv
python src/main.py --data data/produccion_reto.csv
```

## 4. Descripcion del proceso

Primero abri el proyecto y revise sus carpetas principales: `data`, `src`, `docs`, `taller`, `tests` y `outputs`. Luego ejecute el diagnostico del entorno para confirmar que Python funcionaba correctamente y que las carpetas necesarias existian.

Despues ejecute `python src/main.py`, que uso el archivo `data/produccion_semana.csv`. El programa leyo los registros, valido los datos, calculo totales y promedios de leche y maiz, genero alertas, creo reportes en TXT y JSON, hizo una copia de respaldo del CSV y actualizo el dashboard HTML.

Tambien ejecute `python src/main.py --data data/produccion_con_errores.csv` para observar las advertencias de validacion. Finalmente ejecute `python src/main.py --data data/produccion_reto.csv` para probar la mejora propia.

## 5. Evidencias

Las capturas se guardaron en la carpeta `evidencias`:

1. `01_proyecto_vscode.png`
2. `02_diagnostico_ok.png`
3. `03_ejecucion_principal.png`
4. `04_validacion_errores.png`
5. `05_dashboard.png`
6. `06_dashboard_alertas.png`

## 6. Errores o advertencias encontradas

Con el archivo `produccion_con_errores.csv`, aparecieron 5 problemas de validacion:

- Fila 3: dato no numerico en leche.
- Fila 4: maiz negativo.
- Fila 5: fecha invalida.
- Fila 6: leche con valor demasiado alto para la practica.
- Fila 7: animales escritos como texto en vez de numero.

Estos datos no son confiables porque pueden generar decisiones incorrectas. Por ejemplo, un dato negativo o una fecha mala puede alterar reportes, promedios y conclusiones. El programa evita usar las filas invalidas y analiza solo los registros validos.

## 7. Mejora realizada

Se agrego una nueva alerta en `src/fincadata/analytics.py`: cuando un registro tiene menos de 17 animales observados, el sistema genera una advertencia. Esta mejora ayuda a detectar dias donde el conteo de animales puede estar incompleto o donde hubo baja asistencia.

La mejora se probo con:

```bash
python src/main.py --data data/produccion_reto.csv
```

Resultado: el archivo del reto genero 7 alertas, incluyendo la nueva alerta de pocos animales observados.

## 8. Conclusion y reflexion

Aprendi que un script permite automatizar tareas que se repiten, como leer datos, calcular resultados, generar reportes y crear archivos de salida. Esto ahorra tiempo y reduce errores manuales.

Sobre los respaldos, aprendi que son copias de seguridad que ayudan a proteger la informacion original. Si el archivo principal se pierde o se modifica por error, el respaldo permite recuperar los datos.

Sobre los reportes, aprendi que sirven para presentar la informacion de forma clara. En este proyecto, el reporte muestra totales, promedios, tendencias, alertas y problemas de validacion.

Esta actividad se relaciona con problemas reales porque muchas fincas, negocios o comunidades necesitan registrar informacion, revisarla y tomar decisiones con datos confiables. Validar los datos antes de usarlos es importante porque una decision basada en informacion incorrecta puede causar perdidas o conclusiones equivocadas.
