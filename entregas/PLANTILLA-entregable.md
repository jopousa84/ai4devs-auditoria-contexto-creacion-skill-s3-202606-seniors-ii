# Entregable · Sesión 3 — Copilotos IA

- **Nombre / usuario:** Jorge Pousa
- **Fecha de entrega:** 23/06/2026
- **Repo auditado en la Parte A** (solo tipo/contexto, NO el código): Repo de una implementación simple de detección de un listado de palabras (thesaurus) en un documento.

---

## 1. Hallazgos de la auditoría (Parte A)

> 3-5 cosas que el agente **no pudo inferir** del código y que tendrías que decirle explícitamente.
> Redáctalas para que otra persona las entienda sin contexto adicional. **Sin código propietario ni secretos.**

1. Menciona GTAA pero no explica que es (Gemeenschappelijke Thesaurus Audiovisuele Archieven (en neerlandés), que se traduce como Tesauro Común de Archivos Audiovisuales)
2. No menciona nada de que implica la normalización de los textos (lowercase, etc).
3. 'stopwords.txt        ← palabras vacías en holandés' es un comentario que confunde y no es acertado


---

## 2. SKILL.md de la skill creada (Parte B)

> Pega aquí el contenido completo de tu `.claude/skills/<nombre-skill>/SKILL.md`
> (o enlaza al archivo en tu repositorio sandbox).

```markdown
---
name: benchmark
description: Benchmarkea el endpoint POST /thesaurus/extract: envía uno o varios textos de prueba, mide tiempo de respuesta, cuenta términos detectados por tipo, y compara contra una línea base anterior si existe. Úsala cuando el usuario diga "benchmark", "cuántos términos detecta", "midé el rendimiento", "comparé antes y después del cambio", "mejoró la detección", "probá con este texto", o cualquier variante. También úsala proactivamente si se modificó ThesaurusService, TermService, TextUtil, o el CSV de datos.
---

<!-- cuerpo de tu skill -->
```
Agregué la skill en un archivo

---

## 3. Diario de decisiones

*Skill creada:* [nombre y propósito en una línea]

*Decisiones de diseño tomadas:*
- Decisión 1: No quería caer en algo simple como 'correr la aplicación y verificar que anda'
- Decisión 2: Quería pensar algo que sea útil para esta aplicación, que me pueda ayudar a mejorarla a futuro.

*Qué me resultó fácil:*
-

*Qué me resultó ambiguo o difícil de decidir:*
- Lo expresado en la decisión 2

*Tiempo real invertido:*
- 40 min

*Qué probarías si tuvieras más tiempo:*
- Jugaría más con las Skills ejecutandolas y ver que me aportan.

*¿Usaste IA para crear la skill?* (qué partes generaste con IA y qué partes decidiste tú)
- Si. Le dije que quería lograr, y me dijo como lo iba a implementar.

### Resultado de la prueba (Paso 8)

- ¿Se activó cuando lo esperabas? No, me pedía que la aplicación la levantara yo primero. Pero luego de eso, funcionó.
- ¿El resultado fue el que querías? Si, pero esperaba que probara con documentos más grandes. Pero la salida fue buena.
- Si no, ¿qué crees que falló? (no la "arregles" — documenta el primer intento)
