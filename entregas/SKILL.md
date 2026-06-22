---
name: benchmark
description: >
  Benchmarkea el endpoint POST /thesaurus/extract: envía uno o varios textos de
  prueba, mide tiempo de respuesta, cuenta términos detectados por tipo, y
  compara contra una línea base anterior si existe. Úsala cuando el usuario diga
  "benchmark", "cuántos términos detecta", "midé el rendimiento", "comparé antes
  y después del cambio", "mejoró la detección", "probá con este texto", o
  cualquier variante. También úsala proactivamente si se modificó ThesaurusService,
  TermService, TextUtil, o el CSV de datos.
---

## Flujo

1. Verificar que la app esté corriendo en http://localhost:8081 (si no, avisar al usuario).
2. Construir el conjunto de textos de prueba (ver sección "Textos de prueba").
3. Para cada texto: llamar al endpoint y medir tiempo de respuesta.
4. Agregar resultados y mostrar el reporte (ver sección "Formato de reporte").
5. Si existe un benchmark anterior guardado, comparar y mostrar el delta.
6. Guardar el resultado en `.claude/benchmark-results/latest.json`.

## Llamar al endpoint

```bash
curl -s -w "\n%{time_total}" -X POST http://localhost:8081/thesaurus/extract \
  -H "Content-Type: text/plain" \
  -d "<texto>"
```

El `-w "\n%{time_total}"` agrega el tiempo total en segundos al final del output.
Separar el JSON del tiempo: la última línea es el tiempo, el resto es el JSON.

Repetir cada texto **3 veces** y tomar la mediana del tiempo (la primera llamada
puede ser más lenta por JIT warming).

## Textos de prueba

Si el usuario no provee textos propios, usar estos por defecto — cubren los
cuatro tipos del tesauro:

```
TEXT_1 (geografischenamen):
"De burgemeester van Amsterdam bezocht Bratislava vorig jaar tijdens een conferentie in Berlijn."

TEXT_2 (persoonsnamen):
"Het interview met de regisseur werd gepubliceerd in het tijdschrift."

TEXT_3 (onderwerpen + namen):
"De documentaire gaat over de geschiedenis van de Nederlandse televisie en radio."

TEXT_4 (mixto largo):
"Amsterdam is een stad met een rijke geschiedenis. De burgemeester ontving gasten uit Berlijn en Bratislava. Het programma werd uitgezonden op de Nederlandse televisie."
```

Si el usuario provee su propio texto, úsalo en lugar de (o además de) estos.

## Formato de reporte

```
## Benchmark Thesaurus — <fecha y hora>

### Resultados por texto

| Texto | Términos detectados | Tipos | Tiempo mediana |
|-------|--------------------:|-------|---------------:|
| TEXT_1 | 3 | geografischenamen(3) | 42ms |
| TEXT_2 | 1 | persoonsnamen(1) | 38ms |
| ...   | ...                 | ...   | ...            |

### Totales
- Total términos detectados: N
- Distribución por tipo:
  - geografischenamen: X (XX%)
  - persoonsnamen: X (XX%)
  - onderwerpen: X (XX%)
  - namen: X (XX%)
- Tiempo promedio por petición: XXms
- Tiempo total (todas las peticiones): XXms

### Términos detectados (detalle)
<lista de todos los términos únicos encontrados, agrupados por tipo>
```

Si hay benchmark anterior en `.claude/benchmark-results/latest.json`, agregar:

```
### Delta vs. baseline (<fecha baseline>)
- Términos detectados: +N / -N / sin cambio
- Tiempo promedio: +Xms / -Xms (X%)
- Términos nuevos: [lista]
- Términos perdidos: [lista]
```

## Guardar resultado

Al terminar, guardar en `.claude/benchmark-results/latest.json`:

```json
{
  "timestamp": "ISO-8601",
  "git_commit": "<hash corto del commit actual>",
  "results": [
    {
      "text_id": "TEXT_1",
      "terms": [{"term": "Amsterdam", "type": "geografischenamen"}],
      "term_count": 1,
      "median_time_ms": 42
    }
  ],
  "totals": {
    "term_count": 5,
    "avg_time_ms": 40,
    "by_type": {"geografischenamen": 3, "persoonsnamen": 1, "onderwerpen": 1}
  }
}
```

Crear el directorio si no existe. Si ya hay un `latest.json`, moverlo a
`previous.json` antes de guardar el nuevo.
