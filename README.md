# prep-clase

Una skill para Claude pensada para docentes universitarios que no quieren entrar a una clase con casos de 2018, bibliografía desactualizada o un PPT genérico.

Cuando se activa, recolecta cinco datos clave (tema, bibliografía, nivel, modalidad y duración), hace cuatro búsquedas en paralelo (académica, noticias del último mes, foros de discusión real, casos concretos recientes), chequea si la bibliografía aportada está actualizada para ese dominio, y devuelve un plan de clase estructurado con tiempos asignados más un esqueleto de slides.

## Qué hace distinto

La mayoría de los chats genéricos te devuelven un plan de clase plausible. Esta skill suma lo que casi nadie hace:

- **Investiga el tema antes de armar la clase**, no después. Lo hace siempre, aunque parezca que ya sabe del tema.
- **Va al foro correcto según el dominio**: Hacker News y Stack Exchange para tech, r/consulting para management, IESALC-UNESCO para educación superior, JD Underground para derecho, Bogleheads para finanzas, y así.
- **Chequea la bibliografía** que vos le pasás. Marca lo viejo (5+ años es viejo en IA o marketing digital; está perfecto en filosofía o matemática pura) y sugiere reemplazos.
- **Estructura pedagógica con tiempos** que suman la duración total del módulo. Apertura, marco conceptual, casos, actividad, síntesis, cierre — no monólogo de 90 minutos.
- **Dos o tres opciones de actividad** para que elijas según el grupo, no una sola.
- **Tres a cinco preguntas difíciles anticipadas** que pueden aparecer en clase, con esquema de respuesta para cada una.
- **Ajustes específicos por modalidad** (online sincrónico tiene reglas distintas a presencial) y por nivel (grado inicial vs posgrado vs capacitación corporativa).
- **Cada caso, paper, noticia y foro lleva su fuente al lado**. Nada de "según un estudio reciente" sin la referencia.

## Instalación

**Opción 1: descargar el archivo `.skill`**

1. Descargá [`prep-clase.skill`](./prep-clase.skill) de este repo.
2. Abrí Claude (web, desktop o app) y andá a Settings → Capabilities → Skills.
3. Cargá el archivo `.skill`.
4. Listo.

**Opción 2: clonar y armar tu propia versión**

```bash
git clone https://github.com/alejandrogiu/prep-clase.git
cd prep-clase
# Editá prep-clase/SKILL.md si querés adaptarla
```

Después podés empaquetarla con el [skill-creator de Anthropic](https://github.com/anthropics/claude-skills) o cargar el directorio directamente si tu entorno lo permite.

## Cómo se usa

Una vez instalada, se activa sola con frases como:

- *"Tengo que dar una clase de segmentación STP en marketing B2B"*
- *"Armame un módulo sobre redes neuronales para alumnos de tercer año de Ingeniería"*
- *"Mañana doy 90 minutos sobre estrategia competitiva en MBA"*
- *"Preparame el material para una capacitación corporativa sobre IA generativa"*
- *"Clase de Constitución Nacional, grado, presencial, 2 horas"*

Si no le pasaste todos los datos clave, te los pide una vez en bloque.

## Para quién es

- Docentes universitarios de grado y posgrado.
- Profesionales que dan capacitación corporativa.
- Formadores de programas ejecutivos.
- Coordinadores académicos que arman material docente.

No requiere conocimientos técnicos para usarla — solo Claude.

## Estructura del repo

```
prep-clase/
├── README.md
├── LICENSE
├── prep-clase.skill          ← archivo para descarga directa
└── prep-clase/
    └── SKILL.md              ← código fuente de la skill
```

## Contribuir

Si la usás y se te ocurre algo que mejoraría, abrí un issue o un PR. Especialmente bienvenidos:

- Foros adicionales por dominio que no estén mapeados (mucho ojo a campos no tech: arquitectura, agronomía, ciencias sociales).
- Ajustes a la estructura pedagógica para modalidades que no cubrí bien.
- Templates de slides más afinados para programas específicos.

## Licencia

MIT. Usala, modificala, compartila, lo que necesites.

## Quién la armó

[Alejandro Giuffrida](https://www.linkedin.com/in/alejandrogiuffrida/). Si la usás y te sirvió, contame en LinkedIn cómo te fue — me sirve para mejorarla.
