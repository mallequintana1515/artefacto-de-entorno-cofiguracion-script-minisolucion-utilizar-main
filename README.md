# FincaData Pro - Actividad 3

## Semana 12: artefacto del entorno

Grupo: Equipo 1  
Integrantes: Yesica, Mayerli y Doralba

## 1. Descripcion del proyecto

FincaData Pro es una mini-solucion en Python para automatizar tareas repetitivas de una finca. El programa lee datos de produccion diaria de leche y maiz, valida errores, calcula indicadores, genera reportes, crea respaldos y produce un dashboard HTML.

## 2. Problema que resuelve

La finca necesita revisar datos de produccion cada semana y conservar copias de seguridad. Hacerlo manualmente toma tiempo y puede generar errores. Este artefacto automatiza el analisis, la generacion de reportes y los respaldos.

## 3. Archivos de entrada

Los datos estan en la carpeta `data`:

```text
data/produccion_semana.csv
data/produccion_con_errores.csv
data/produccion_reto.csv
```

## 4. Como ejecutar

Primero se puede comprobar el entorno:

```bash
python src/diagnostico_entorno.py
```

Luego se ejecuta el programa principal:

```bash
python src/main.py
```

Para probar validacion de errores:

```bash
python src/main.py --data data/produccion_con_errores.csv
```

Para probar el archivo del reto:

```bash
python src/main.py --data data/produccion_reto.csv
```

## 5. Salidas generadas

El programa genera:

- Reportes TXT y JSON en `outputs/reportes`.
- Respaldos CSV en `outputs/respaldos`.
- Dashboard HTML en `outputs/dashboard/index.html`.
- Logs tecnicos en `outputs/logs`.
- Evidencias visuales en `evidencias`.

## 6. Mejora propia

Se agrego una alerta nueva en `src/fincadata/analytics.py`: si un registro tiene menos de 17 animales observados, el sistema muestra una advertencia.

Esta mejora ayuda a detectar dias donde el conteo de animales puede estar incompleto o donde la observacion no representa bien la produccion real de la finca.

## 7. Actividades completadas

- Taller practico respondido en `taller/TALLER_PRACTICO.md`.
- Bitacora completada en `taller/BITACORA_PLANTILLA.md` y `taller/BITACORA_COMPLETADA.md`.
- Checklist marcado en `taller/CHECKLIST_ENTREGA.md`.
- README de entrega en `taller/README_PLANTILLA_ENTREGA.md` y `taller/README_ENTREGA_COMPLETADO.md`.
- Retos documentados en `ejercicios_estudiante`.
- Capturas organizadas en `evidencias`.

## 8. Conclusion

El proyecto demuestra como un script puede automatizar una tarea real: leer datos, validarlos, analizarlos, generar reportes, crear respaldos y mostrar resultados visuales. Tambien permite practicar el uso profesional del entorno de programacion con terminal, archivos, evidencias y documentacion.
