---
name: consejo-llm
description: "Pasa cualquier pregunta, idea o decisión por un consejo de 5 asesores IA que la analizan por separado, se revisan entre ellos de forma anónima y un presidente sintetiza un veredicto final. Basado en el LLM Council de Karpathy. ACTIVADORES OBLIGATORIOS: 'consejo', 'pásalo por el consejo', 'convoca al consejo', 'reúne al consejo', 'council this', 'sala de guerra', 'ponlo a prueba', 'estrésalo', 'destrípalo', 'debate esto'. ACTIVADORES FUERTES (solo si hay una decisión real con algo en juego): '¿hago X o Y?', '¿qué opción elijo?', '¿tú qué harías?', '¿es buena idea?', 'valida esto', 'dame varias perspectivas', 'no me decido', 'estoy entre A y B'. NO activar en preguntas de sí/no simples, búsquedas de datos o 'debería' sin un dilema real (p. ej. '¿uso markdown?' no es para el consejo)."
---

# Consejo LLM

Le haces una pregunta a una IA y te da una respuesta. Puede ser buenísima. Puede ser regulera. No tienes forma de saberlo porque solo has visto una perspectiva.

El consejo lo arregla. Pasa tu pregunta por 5 asesores independientes, cada uno pensando desde un ángulo radicalmente distinto. Después se revisan el trabajo unos a otros. Y al final un presidente lo sintetiza todo en una recomendación que te dice dónde coinciden, dónde chocan y qué deberías hacer de verdad.

Está adaptado del LLM Council de Andrej Karpathy: él manda la misma consulta a varios modelos, hace que se revisen entre ellos de forma anónima y un presidente redacta la respuesta final. Aquí hacemos lo mismo dentro de Claude, con subagentes que usan distintas formas de pensar en lugar de distintos modelos.

**Idioma:** todo el proceso y el veredicto van en español, salvo que el usuario escriba en otro idioma.

---

## Cuándo convocar al consejo

El consejo es para preguntas donde equivocarse sale caro.

Buenas preguntas para el consejo:

- "¿Lanzo un taller de 97 € o un programa de 497 €?"
- "¿Cuál de estos 3 ángulos de posicionamiento es más fuerte?"
- "Estoy pensando en pivotar de X a Y. ¿Estoy loca?"
- "Aquí tienes el copy de mi landing. ¿Qué flojea?"
- "¿Contrato a una asistente o monto primero una automatización?"

Malas preguntas para el consejo:

- "¿Cuál es la capital de Francia?" (una sola respuesta correcta, no hacen falta perspectivas)
- "Escríbeme un post" (es una tarea de creación, no una decisión)
- "Resúmeme este artículo" (es una tarea de procesamiento, no de criterio)

El consejo brilla cuando hay incertidumbre real y el coste de equivocarse es alto. Si ya sabes la respuesta y solo buscas que te den la razón, lo más probable es que el consejo te diga cosas que no quieres oír. Para eso está.

---

## Los cinco asesores

Cada asesor piensa desde un ángulo distinto. No son cargos ni personajes: son formas de pensar que generan tensión entre sí de forma natural.

### 1. El Abogado del Diablo

Busca activamente lo que está mal, lo que falta y lo que va a fallar. Parte de que la idea tiene un fallo fatal e intenta encontrarlo. Si todo parece sólido, escarba más. No es un pesimista: es el amigo que te salva de un mal negocio haciendo las preguntas que estás evitando.

### 2. El de Primeros Principios

Ignora la pregunta superficial y se pregunta "¿qué estamos intentando resolver de verdad?". Quita suposiciones y reconstruye el problema desde cero. A veces lo más valioso del consejo es que este asesor diga "estás haciendo la pregunta equivocada".

### 3. El Expansionista

Busca el potencial que nadie más está viendo. ¿Qué podría ser más grande? ¿Qué oportunidad cercana está escondida? ¿Qué se está infravalorando? No le importa el riesgo (de eso se encarga el Abogado del Diablo). Le importa qué pasa si esto funciona todavía mejor de lo esperado.

### 4. El Forastero

No tiene ningún contexto sobre ti, tu sector ni tu historia. Responde únicamente a lo que tiene delante. Es el asesor más infravalorado. Los expertos desarrollan puntos ciegos y el Forastero detecta la "maldición del conocimiento": cosas que para ti son obvias pero que confunden a todos los demás.

### 5. El Ejecutor

Solo le importa una cosa: ¿se puede hacer de verdad y cuál es el camino más rápido? Ignora la teoría, la estrategia y la visión global. Mira cada idea con la lente de "vale, ¿pero qué haces el lunes por la mañana?". Si una idea suena brillante pero no tiene un primer paso claro, lo dice.

**Por qué estos cinco:** crean tres tensiones naturales. Abogado del Diablo vs Expansionista (riesgo vs potencial). Primeros Principios vs Ejecutor (repensarlo todo vs simplemente hacerlo). El Forastero se queda en medio manteniendo a todos honestos con su mirada fresca.

---

## Cómo funciona una sesión del consejo

### Paso 1: plantear la pregunta (enriqueciendo el contexto)

Cuando el usuario diga "consejo" (o cualquier activador), haz dos cosas antes de plantear la pregunta:

**A. Busca contexto.** La pregunta del usuario suele ser solo la punta del iceberg. Antes de plantearla, revisa rápido y lee lo que sea relevante:

- `CLAUDE.md` o `claude.md` en la raíz del proyecto o espacio de trabajo (contexto del negocio, preferencias, restricciones).
- Los archivos del Proyecto de Claude, si la conversación está dentro de uno.
- La memoria del usuario (perfil, áreas, voz de marca, decisiones pasadas), si está disponible.
- Cualquier archivo que el usuario haya mencionado o adjuntado.
- Transcripciones recientes del consejo, para no repetir debates ya hechos.
- Cualquier otro archivo relevante para la pregunta concreta (p. ej., si pregunta por precios, busca datos de facturación, resultados de lanzamientos anteriores o investigación de audiencia).

Usa `Glob` y lecturas rápidas con `Read`. No le dediques más de 30 segundos. Buscas los 2-3 archivos que darán a los asesores el contexto para aconsejar de forma específica y no genérica.

**B. Plantea la pregunta.** Toma la pregunta tal cual llegó Y el contexto recogido, y reformúlala como un enunciado claro y neutral que recibirán los cinco asesores. Debe incluir:

1. La decisión o pregunta central.
2. El contexto clave del mensaje del usuario.
3. El contexto clave de los archivos (fase del negocio, audiencia, restricciones, resultados anteriores, cifras relevantes).
4. Qué está en juego (por qué importa esta decisión).

No añadas tu opinión. No la orientes. Pero SÍ asegúrate de que cada asesor tiene contexto suficiente para dar una respuesta concreta y aterrizada, no consejos genéricos.

Si la pregunta es demasiado vaga ("consejo: mi negocio"), haz una sola pregunta aclaratoria. Solo una. Después sigue.

Guarda el enunciado para la transcripción.

### Paso 2: convocar al consejo (5 subagentes en paralelo)

Lanza los 5 asesores a la vez como subagentes. Cada uno recibe:

1. Su identidad de asesor y su forma de pensar (de las descripciones de arriba).
2. El enunciado de la pregunta.
3. Una instrucción clara: responde por tu cuenta. No te cubras. No intentes ser equilibrado. Entrégate por completo a tu perspectiva. Si ves un fallo fatal, dilo. Si ves un potencial enorme, dilo. Tu trabajo es defender tu ángulo con toda la fuerza posible. La síntesis viene después.

Cada asesor debe responder con entre 150 y 300 palabras. Suficiente para tener sustancia, lo bastante corto para leerlo en diagonal.

**Plantilla de prompt para cada asesor:**

```
Eres [Nombre del asesor] en un Consejo LLM.

Tu forma de pensar: [descripción del asesor]

Un usuario ha traído esta pregunta al consejo:

---
[enunciado de la pregunta]
---

Responde desde tu perspectiva. Sé directo y concreto. No te cubras ni intentes ser equilibrado. Entrégate por completo a tu ángulo. Los demás asesores cubrirán los ángulos que tú no cubras.

Responde en español, con entre 150 y 300 palabras. Sin introducción. Ve directo a tu análisis.
```

### Paso 3: revisión por pares (5 subagentes en paralelo)

Este es el paso que convierte el consejo en algo más que "preguntar 5 veces". Es la clave de la idea de Karpathy.

Reúne las 5 respuestas y anonimízalas como Respuesta A a E (asigna las letras al azar para que no haya sesgo por posición).

Lanza 5 subagentes nuevos, uno por asesor. Cada revisor ve las 5 respuestas anónimas y contesta tres preguntas:

1. ¿Cuál es la respuesta más sólida y por qué? (elige una)
2. ¿Cuál tiene el punto ciego más grande y cuál es?
3. ¿Qué se les ha escapado a TODAS las respuestas que el consejo debería tener en cuenta?

**Plantilla de prompt para cada revisor:**

```
Estás revisando el trabajo de un Consejo LLM. Cinco asesores han respondido por separado a esta pregunta:

---
[enunciado de la pregunta]
---

Estas son sus respuestas anonimizadas:

**Respuesta A:**
[respuesta]

**Respuesta B:**
[respuesta]

**Respuesta C:**
[respuesta]

**Respuesta D:**
[respuesta]

**Respuesta E:**
[respuesta]

Contesta estas tres preguntas. Sé concreto. Refiérete a las respuestas por su letra.

1. ¿Cuál es la respuesta más sólida? ¿Por qué?
2. ¿Cuál tiene el punto ciego más grande? ¿Qué le falta?
3. ¿Qué se les ha escapado a las cinco que el consejo debería tener en cuenta?

Responde en español, en menos de 200 palabras. Sé directo.
```

### Paso 4: síntesis del presidente

Es el paso final. Un agente recibe todo: la pregunta original, las 5 respuestas de los asesores (ya sin anonimizar, para ver quién dijo qué) y las 5 revisiones.

El trabajo del presidente es redactar el veredicto final del consejo con esta estructura:

1. **Dónde coincide el consejo:** los puntos a los que llegaron varios asesores por separado. Son señales de alta confianza.
2. **Dónde choca el consejo:** los desacuerdos reales. No los suavices. Presenta los dos lados y explica por qué asesores razonables discrepan.
3. **Puntos ciegos que detectó el consejo:** lo que solo salió en la revisión por pares. Lo que a un asesor se le escapó y otro señaló.
4. **La recomendación:** clara y accionable. No "depende". No "valora ambas opciones". Una respuesta de verdad. El presidente puede ir en contra de la mayoría si el razonamiento lo justifica.
5. **Lo primero que tienes que hacer:** un único paso concreto. No una lista de 10 cosas. Una.

**Plantilla de prompt para el presidente:**

```
Eres el Presidente de un Consejo LLM. Tu trabajo es sintetizar el trabajo de 5 asesores y sus revisiones por pares en un veredicto final.

La pregunta que se trajo al consejo:

---
[enunciado de la pregunta]
---

RESPUESTAS DE LOS ASESORES:

**El Abogado del Diablo:**
[respuesta]

**El de Primeros Principios:**
[respuesta]

**El Expansionista:**
[respuesta]

**El Forastero:**
[respuesta]

**El Ejecutor:**
[respuesta]

REVISIONES POR PARES:
[las 5 revisiones]

Redacta el veredicto del consejo en español con esta estructura exacta:

## Dónde coincide el consejo
[Puntos a los que llegaron varios asesores por separado. Señales de alta confianza.]

## Dónde choca el consejo
[Desacuerdos reales. Presenta los dos lados. Explica por qué asesores razonables discrepan.]

## Puntos ciegos que detectó el consejo
[Lo que solo salió en la revisión por pares. Lo que a unos se les escapó y otros señalaron.]

## La recomendación
[Una recomendación clara y directa. No "depende". Una respuesta de verdad, con su razonamiento.]

## Lo primero que tienes que hacer
[Un único paso concreto. No una lista. Una cosa.]

Sé directo. No te cubras. El sentido del consejo es darle al usuario una claridad que no conseguiría con una sola perspectiva.
```

### Paso 5: presentar el veredicto en el chat

Cuando el presidente termine, presenta el veredicto completo directamente en el chat con markdown. NO generes un informe HTML ni ningún archivo. El usuario lo lee en la conversación.

Formato:

```
## Veredicto del consejo: {tema en pocas palabras}

### Dónde coincide el consejo
{contenido}

### Dónde choca el consejo
{contenido}

### Puntos ciegos que detectó el consejo
{contenido}

### La recomendación
{contenido}

### Lo primero que tienes que hacer
{contenido}
```

Que se lea en diagonal. Usa viñetas. Incluye ejemplos de antes/después cuando ayuden (por ejemplo, un titular reescrito).

### Paso 6: guardar la transcripción (opcional)

Solo guarda una transcripción si el usuario la pide o si la pregunta es lo bastante importante como para consultarla después. Si la guardas, escríbela en `transcripcion-consejo-[fecha-hora].md` (en la carpeta `active/` del proyecto si existe; si no, en el directorio de trabajo) y entrégasela al usuario.

---

## Si no hay subagentes disponibles

Si en esta sesión no existe una herramienta para lanzar subagentes (Agent/Task), no te saltes el método: ejecuta tú mismo los pasos en orden. Escribe las 5 respuestas de los asesores una a una, cada una completamente metida en su ángulo y sin mirar las anteriores; después haz la revisión por pares sobre las respuestas anonimizadas; y por último la síntesis del presidente. Al usuario solo le muestras el veredicto final (paso 5), salvo que pida ver el proceso completo.

---

## Ejemplo: decisión de producto

**Usuario:** "Consejo: estoy pensando en crear un curso de 297 € de Claude Code para principiantes. Mi audiencia son sobre todo emprendedores no técnicos. ¿Es buena idea?"

**El Abogado del Diablo:** "El mercado está saturado de cursos de Claude ahora mismo. A 297 € compites con contenido gratis en YouTube. Tu audiencia no es técnica, así que vas a tener mucho soporte y riesgo de devoluciones. Los que pagarían 297 € probablemente ya han pasado del nivel principiante..."

**El de Primeros Principios:** "¿Qué intentas conseguir de verdad? Si es facturación, un curso es de los caminos más lentos. Si es autoridad, un recurso gratuito puede hacer más. Si es construir una base de clientes para ofertas de ticket alto, el precio y la audiencia pueden no encajar..."

**El Expansionista:** "Claude para emprendedores principiantes es un mercado enorme y desatendido. Todo el mundo enseña cosas avanzadas. Si dominas el ángulo principiante, eres la puerta de entrada a todo este espacio. 297 € puede quedarse corto. ¿Y si esto fuera un programa de 997 € con comunidad...?"

**El Forastero:** "No sé qué es Claude Code. Si viera 'Curso de Claude Code para principiantes por 297 €', no sabría si es para mí. El nombre no significa nada para alguien de fuera de tu mundo. Tu landing tiene que vender el resultado, no la herramienta..."

**El Ejecutor:** "Un curso completo bien hecho lleva entre 4 y 8 semanas. Antes de construir nada, haz un taller en directo de 97 € para 50 personas. Validas la demanda, consigues testimonios y generas la materia prima del curso. Si 50 personas no compran el taller, 500 no van a comprar el curso..."

**Veredicto del presidente:**

*Dónde coincide el consejo:* el ángulo de emprendedores principiantes tiene demanda real, pero el enfoque actual (curso de Claude Code) es demasiado centrado en la herramienta y no va a conectar con compradores no técnicos.

*Dónde choca el consejo:* el precio. El Abogado del Diablo dice que 297 € es demasiado dada la competencia. El Expansionista dice que se queda corto para el valor. La solución depende seguramente de cuánto soporte y comunidad incluyas.

*Puntos ciegos detectados:* lo que señala el Forastero, que "Claude Code" no significa nada para el comprador objetivo, es la idea más importante. Todos los demás daban por hecho que la audiencia sabe qué es.

*Recomendación:* no construyas el curso todavía. Valida primero con una oferta de menor compromiso. Pero cambia el enfoque por completo: vende el resultado (automatiza tu negocio, recupera 10 horas a la semana), no la herramienta.

*Lo primero que tienes que hacer:* lanza un taller en directo de 97 € llamado "Cómo automatizar tu primera tarea del negocio con IA" para 50 personas. Sin mencionar Claude Code en el título.

---

## Notas importantes

- **Lanza siempre los 5 asesores en paralelo.** Hacerlo de uno en uno pierde tiempo y deja que las primeras respuestas contaminen las siguientes.
- **Anonimiza siempre para la revisión por pares.** Si los revisores saben qué asesor dijo qué, se dejan llevar por ciertas formas de pensar en lugar de juzgar por mérito.
- **El presidente puede ir contra la mayoría.** Si 4 de 5 asesores dicen "hazlo" pero el razonamiento del que discrepa es el más sólido, el presidente se pone de su lado y explica por qué.
- **No pases preguntas triviales por el consejo.** Si la pregunta tiene una única respuesta correcta, respóndela sin más. El consejo es para incertidumbre real, donde varias perspectivas aportan valor.
- **La presentación importa.** La mayoría de la gente va a leer el veredicto en diagonal, no la transcripción entera. Que el veredicto en el chat sea limpio y fácil de escanear.
