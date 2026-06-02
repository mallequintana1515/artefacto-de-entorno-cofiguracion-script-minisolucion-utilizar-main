# Reto 2: proponer una nueva alerta

## Mejora realizada

Se agrego una nueva alerta al sistema:

```text
Si los animales observados son menos de 17, generar advertencia.
```

La mejora se implemento en `src/fincadata/analytics.py`. Ahora el programa muestra una alerta cuando un registro tiene menos de 17 animales observados.

## Por que se hizo

Un conteo bajo de animales puede indicar que el registro del dia esta incompleto o que la observacion no representa bien la produccion real de la finca.

## Como se probo

Se ejecuto:

```bash
python src/main.py --data data/produccion_reto.csv
```

El archivo del reto genero 7 alertas, incluyendo la nueva alerta de pocos animales observados.
