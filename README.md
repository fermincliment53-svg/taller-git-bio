# Análisis reproducible de TSV y FASTA

## Propósito
Completa aquí qué filtra el análisis y qué problema de identificadores revisa.

## Requisitos
Bash y utilidades Unix. Git sirve para versionar; GitHub aloja el repositorio.

## Entradas
- datos/muestras.tsv: explica qué representa cada fila.
- datos/secuencias.fasta: indica cómo se relacionan sus IDs con el TSV.

## Ejecución
Desde la raíz del repositorio:

```bash
bash scripts/analizar.sh 500
```

## Salidas y verificación
Completa los nombres de tres salidas y explica cómo comprobarlas.

Interpretación: los IDs faltantes se revisan antes de renombrar muestras.

## Límites
Datos sintéticos; el taller no permite hacer inferencias biológicas. Cambio en guia a
