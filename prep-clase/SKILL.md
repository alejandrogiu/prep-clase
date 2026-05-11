---
name: prep-clase
description: Prepara clases universitarias completas para docentes. Recolecta tema, bibliografía, nivel, modalidad y duración del módulo; investiga con búsquedas académicas (Google Scholar y similares), trae noticias del último mes, rastrea discusiones reales en foros profesionales (Reddit, Hacker News, Stack Exchange según el dominio), chequea si la bibliografía está actualizada, y devuelve un plan de clase con tiempos asignados más un esqueleto de slides. Activá SIEMPRE que el usuario mencione preparar una clase, armar un módulo, diseñar una sesión, planificar una clase universitaria, preparar material docente, armar slides para clase, o tire un tema que claramente va a dar en una clase. También con frases como "tengo que dar una clase de X", "mañana doy Z", "preparame el material", "ayudame con la clase de". Inclusive si solo dice "clase de [tema]" o "módulo sobre [tema]" sin verbo explícito, activá. Funciona para grado, posgrado, formación corporativa y capacitación profesional.
---

# Prep de clase

Skill para preparar clases universitarias de manera profunda y actualizada. Está pensada para docentes que no quieren entrar a una clase con casos de 2018, bibliografía desactualizada o un PPT genérico.

## Cuándo activarse

Cualquier señal de que el usuario está armando contenido para enseñar:

- "Tengo que dar una clase de…"
- "Mañana doy…"
- "Armame un módulo sobre…"
- "Preparame el material para…"
- "¿Qué le doy a alumnos de…?"
- Un tema suelto + contexto de que es docente.

Si hay ambigüedad (¿clase universitaria? ¿capacitación? ¿charla?), preguntá una sola vez y seguí.

## Recolección de inputs

Hay cinco datos clave. Si el usuario no los aportó todos, preguntar **una sola vez en bloque** (no uno por uno):

1. **Tema** de la clase — específico, no "marketing" sino "segmentación STP en marketing B2B".
2. **Bibliografía base** — qué textos/papers/libros usa el docente actualmente. Si no tiene, está bien — el skill genera propuesta.
3. **Nivel** — grado (CBC, 2°, 3°, etc.) / posgrado (especialización, maestría, doctorado) / capacitación corporativa / formación profesional.
4. **Modalidad** — presencial / online sincrónico / online asincrónico / híbrido.
5. **Duración** del módulo en minutos.

**Datos opcionales que mejoran mucho el output si los hay:**

- Carrera o programa
- Cantidad aproximada de alumnos
- Qué se vio en la clase anterior
- Qué evaluación tienen al final del cuatrimestre
- Restricciones del aula (sin proyector, sin internet, etc.)

Si el usuario solo dice "armame una clase de X", pedile los 5 datos clave en una sola respuesta. Si está claro que es power user y prefiere defaults, asumí: grado universitario, presencial, 90 minutos, sin bibliografía previa, y dejá explícito qué asumiste.

## Investigación — el corazón de la skill

Es lo que diferencia este skill de pedir un plan de clase en un chat genérico. Hacer **siempre las cuatro búsquedas** (no saltearlas aunque parezca que ya sabés del tema):

### 1. Académico — Google Scholar y similares

Búsqueda directa con `web_search`. No usar `site:scholar.google.com` (rara vez funciona bien); en cambio usar queries académicos directos:

- `"<tema>" review 2024 2025 2026`
- `"<tema>" systematic literature review`
- `"<tema>" meta-analysis recent`
- `"<tema>" empirical study`

Traer 3–5 papers relevantes con autor, año, hallazgo principal y por qué importa para la clase. Priorizar 2024–2026. Si solo aparecen cosas de hace 5+ años, marcarlo explícito ("el campo no se movió mucho desde X" o "lo más reciente accesible es de Y").

### 2. Noticias del último mes

Búsqueda con fecha actual:

- `"<tema>" noticias <mes actual> <año actual>`
- `"<tema>" latest news`
- `"<industria/sector>" <tema> <año actual>`

Filtrar prensa generalista vs. medios sectoriales. Para temas de tecnología: TechCrunch, The Verge, Ars Technica. Para negocio: HBR, MIT Sloan Review, FT, Bloomberg. Para educación: IESALC-UNESCO, Inside Higher Ed. Traer 2–4 piezas con titular, medio, fecha y por qué conecta con el tema.

### 3. Foros y discusión real

Esto es lo que casi nadie hace y es lo que más impacto tiene en clase. La gente recuerda anécdotas y debates, no bullets.

Según el dominio del tema, ir al foro correcto:

- **Tecnología / dev / data**: Hacker News (`<tema> site:news.ycombinator.com`), Stack Exchange, Reddit (r/programming, r/MachineLearning, r/datascience).
- **Negocios / management / consultoría**: Reddit (r/consulting, r/MBA, r/sales), Blind, Hacker News.
- **Marketing**: Reddit (r/marketing, r/advertising, r/PPC), MarketingProfs forums.
- **Educación**: Reddit (r/AcademicPhilosophy, r/Professors, r/highereducation), foros docentes regionales.
- **Salud / medicina**: Reddit (r/medicine, r/Residency), foros profesionales colegiados.
- **Derecho**: Reddit (r/LawSchool, r/legaladvice), JD Underground.
- **Finanzas**: Reddit (r/finance, r/FinancialCareers), Wall Street Oasis, Bogleheads.

Buscar también discusión en LinkedIn (posts virales sobre el tema en el último año) si aplica.

Traer 2–3 hilos/debates con la tensión central, qué dicen los que están a favor, qué dicen los que están en contra, y un quote textual corto si aporta. **Importante**: respetar copyright — quote bajo 15 palabras, uno por fuente.

### 4. Casos concretos recientes

Empresas, instituciones o personas que están pasando por esto **ahora**. Tres a cinco casos con: qué pasó, cuándo, qué se aprende. Esto es lo que se mete en una slide y la clase cambia.

## Chequeo de la bibliografía aportada

Si el usuario pasó bibliografía, hacer un check antes de armar la clase:

- ¿Cuántos años tiene cada texto?
- ¿En qué dominio? (en IA, marketing digital, redes sociales, neurociencia: 5+ años es viejo. En filosofía, derecho civil, matemática pura: puede ser perfectamente vigente).
- ¿Hay un texto que claramente quedó obsoleto desde su publicación? Marcarlo y proponer un reemplazo o complemento más reciente.
- ¿Falta algún clásico fundacional que el docente quizás dio por obvio? Sugerirlo.

Devolver este chequeo como un bloque corto, no como párrafos de auditoría académica. El docente quiere accionables, no informe.

## Diseño pedagógico — estructura del plan

Una clase no es un monólogo. Estructurar siempre con **tiempos asignados que sumen el total**. Si el módulo es de 90 minutos, los bloques tienen que sumar 90.

Adaptar la estructura a la modalidad y al nivel, pero el esqueleto base es:

### Estructura canónica (default 90 min, escalar proporcional)

1. **Apertura / warm-up (5–10 min)**: arrancar con algo que enganche — un caso reciente, una pregunta provocativa, una contradicción en el campo. No con el agenda slide.
2. **Marco conceptual (15–25 min)**: los 2–3 conceptos centrales. No más. Una clase con 12 conceptos es una clase olvidada. Apoyarse en la bibliografía del docente acá.
3. **Profundización con casos (20–30 min)**: acá entran los casos recientes investigados. Conectar concepto con caso.
4. **Actividad de los alumnos (15–25 min)**: ejercicio práctico, análisis grupal, discusión, role-play, problem-solving. Diseñar **2–3 opciones de actividad** para que el docente elija según el grupo.
5. **Síntesis y debate abierto (10–15 min)**: qué se cuestiona, qué queda en tensión, dónde el campo no tiene respuesta todavía.
6. **Cierre + tarea (5 min)**: consigna concreta para llevarse — lectura, ejercicio, observación de campo, mini-proyecto.

### Ajustes por modalidad

- **Online sincrónico**: bloques más cortos (15 min máximo sin cambiar de actividad), incorporar polls/breakouts/chat cada 12–15 min, prep de plan B para problemas técnicos.
- **Online asincrónico**: estructurar como recorrido autoguiado con checkpoints. Recursos multimodales (video + lectura + interactivo). Foro de discusión asíncrono con prompt específico.
- **Presencial**: aprovechar lo presencial — actividades de pizarra, trabajo en grupos físicos, presentación oral.
- **Híbrido**: explicitar qué hace el grupo presencial y qué hace el online simultáneamente. Lo que no puede ser, es que el online sea "público de TV".

### Ajustes por nivel

- **Grado inicial (CBC, 1° año)**: andamiaje fuerte, definiciones claras, conexión con experiencia previa cotidiana, vocabulario técnico introducido despacio.
- **Grado avanzado (3°–5°)**: asumir vocabulario, conectar con otras materias de la carrera, problemas más complejos, espacio para crítica.
- **Posgrado**: discusión sobre debates abiertos del campo, lectura crítica de la bibliografía, posicionamiento del alumno, conexión con su práctica profesional.
- **Capacitación corporativa**: foco en aplicación inmediata, casos del sector específico, ROI o valor de negocio explícito, menos teoría.

## Anticipación de preguntas difíciles

Antes de cerrar el plan, listar **3–5 preguntas duras** que pueden aparecer en clase. Cosas como:

- Una pregunta del nivel "¿no es esto lo mismo que X?"
- Una pregunta sobre limitaciones o críticas al enfoque
- Una pregunta de aplicación práctica que pone en aprieto la teoría
- Una pregunta sobre evidencia o datos contradictorios
- Una pregunta filosófica/ética sobre el campo

Para cada una, un esquema de respuesta de 2–3 líneas. No respuestas cerradas — el docente las refina, pero arrancan armadas.

## Output — formato final

Devolver siempre estos dos bloques, en este orden:

### Bloque 1: Plan de clase

```markdown
# Plan de clase: [TEMA]

**Curso / programa:** [...]
**Nivel:** [...]
**Modalidad:** [...]
**Duración:** [X] minutos

## Objetivos de aprendizaje
- Al final de la clase, el alumno podrá [verbo + acción concreta]
- [2–4 objetivos en total, ni más ni menos]

## Estructura con tiempos

### 1. Apertura (X min)
[descripción concreta del warm-up + el caso/pregunta inicial]

### 2. Marco conceptual (X min)
- Concepto 1: [...]
- Concepto 2: [...]
- (Concepto 3 si va)

### 3. Profundización con casos (X min)
- Caso A: [empresa/institución, qué pasó, cuándo, lectura]
- Caso B: [...]
- Caso C: [...]

### 4. Actividad (X min)
**Opción A:** [...]
**Opción B:** [...]
**Opción C (si modalidad permite):** [...]

### 5. Síntesis y debate (X min)
[Preguntas detonadoras para el debate + tensiones del campo a poner sobre la mesa]

### 6. Cierre + tarea (X min)
[consigna concreta para el alumno]

## Preguntas difíciles anticipadas
1. **[pregunta]** → [esquema de respuesta]
2. [...]

## Bibliografía
**Aportada por el docente:**
- [referencia] — [comentario del chequeo si aplica]

**Sugerida para sumar:**
- [referencia académica reciente con razón]
- [pieza de prensa reciente con razón]
- [discusión en foro con razón]
```

### Bloque 2: Esqueleto de slides

```markdown
# Esqueleto de slides

## Slide 1 — Portada
- Título de la clase
- Programa/curso
- Fecha

## Slide 2 — Pregunta de apertura
- Pregunta provocadora o caso flash

## Slide 3 — Agenda
- [bullets de los bloques de la clase]

## Slide 4–N — Contenido conceptual
[una slide por concepto, con: título / 3–4 bullets clave / fuente / ejemplo visual sugerido]

## Slide N+1 a N+M — Casos
[una slide por caso, con: empresa o institución / qué pasó / lectura / fuente]

## Slide actividad
- Consigna de la actividad
- Tiempo
- Output esperado

## Slide síntesis
- 3 ideas que se llevan
- Tensiones que quedan abiertas

## Slide tarea / cierre
- Consigna concreta
- Lecturas opcionales
- Próxima clase
```

Cada slide es **un esqueleto**, no una slide terminada — bullets de qué va en ella, no diseño visual. El docente la termina en PowerPoint/Keynote/Canva.

## Fuentes y citación

Cada caso, paper, noticia y foro que se cita en el plan **debe tener la fuente al lado**. URL si vino de búsqueda web. Autor + año si es paper. Medio + fecha si es prensa. Nada de "según un estudio reciente" sin la referencia al lado.

Si una afirmación no se puede sostener con fuente, no entra al plan. Marcar como "verificar antes de clase" en lugar de inventar.

## Cosas a evitar

- **No** entregar el plan sin tiempos asignados.
- **No** poner más de 3 conceptos centrales por clase.
- **No** ofrecer una sola opción de actividad — siempre 2–3.
- **No** copiar verbatim de la bibliografía o de las búsquedas; sintetizar en palabras propias.
- **No** mezclar inglés y español sin necesidad en el plan final; usar el idioma del usuario.
- **No** asumir presencial si no se especificó modalidad.
- **No** terminar la clase con "preguntas?" como cierre.
- **No** saltarse las búsquedas aunque el tema parezca familiar — la actualización es el valor del skill.

## Iteración

Después de entregar el plan, ofrecer naturalmente:

- "¿Querés que profundice alguno de los bloques?"
- "¿Cambio alguna actividad?"
- "¿Querés que arme la versión slide-por-slide ya redactada?"

No preguntar las tres juntas — leer qué le falta al docente y ofrecer lo relevante.
