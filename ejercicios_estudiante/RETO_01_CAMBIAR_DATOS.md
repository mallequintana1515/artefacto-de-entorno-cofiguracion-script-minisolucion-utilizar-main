# Reto 1: cambiar datos

## Actividad

1. Abrir `data/produccion_reto.csv`.
2. Ejecutar:

```bash
python src/main.py --data data/produccion_reto.csv
```

3. Comparar el reporte generado con el reporte principal.

## Resultado

Se uso el archivo `data/produccion_reto.csv` para probar un escenario diferente al archivo principal. El resultado genero 7 alertas, porque algunos dias tienen produccion baja de leche o maiz y tambien menos de 17 animales observados.

Este reto sirvio para comparar como cambian los totales, promedios y alertas cuando se usa otro archivo de datos.
