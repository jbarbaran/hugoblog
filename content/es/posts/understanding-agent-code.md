+++
title = "El código lo escribe el agente. ¿Y quién lo entiende?"
date = 2026-12-23
draft = false
tags = ["ia", "agentes", "code-review", "calidad-de-software", "claude-code"]
categories = ["Tecnología"]
summary = "Tests, hooks, revisión con IA y la pregunta incómoda: ¿hay que obligar a los ingenieros a revisar el código que escriben los agentes? Mi propuesta es obligar a las máquinas y confiar en las personas."

[cover]
image = "/images/agent-code-cover.webp"
alt = "Un robot genera una montaña de código mientras un ingeniero la mira confundido con una lupa"
+++

Pedirle una funcionalidad a un agente de IA y tener una pull request (PR) lista en unos minutos es una maravilla. El problema llega seis meses después, cuando algo falla en producción, abres el fichero y descubres que nadie del equipo sabe por qué está hecho así. Ni siquiera la persona que aparece en el commit.

En 2016 escribí aquí sobre [Clean code](/es/posts/cleancode/) y sobre no saltarse las buenas prácticas por culpa de los plazos. Diez años después la excusa ha cambiado: ahora vamos tan rápido que no da tiempo a leer lo que entregamos.

Mi propuesta se resume en una frase: **obligar a las máquinas y confiar en las personas**. Los tests y los checks no se negocian. La revisión humana se acuerda en equipo, y se concentra donde un error duele de verdad.

## El problema es entender el código

Addy Osmani lo llama [deuda de comprensión](https://addyosmani.com/blog/comprehension-debt/): la distancia entre el código que existe en tu sistema y el que alguna persona entiende de verdad. El código puede estar limpio y los tests en verde, y la deuda seguir creciendo.

Hay algún dato que apunta en esa dirección. En un [ensayo de Anthropic](https://www.anthropic.com/research/AI-assistance-coding-skills) con 52 ingenieros, en su mayoría junior, quienes usaron IA para aprender una librería sacaron un 50 % en un test de comprensión, frente al 67 % de quienes programaron a mano. Eso sí, usaron un asistente de chat y no un agente.

Se puede objetar que da igual: si el código falla, que lo arregle otro agente. Y lo normal es que sea así, porque salvo cataclismo no vamos a dejar de usar IA. Pero **el agente puede escribir el arreglo; alguien tiene que saber si es el correcto**. Si nadie entiende el código, lo único que queda es aceptar lo que proponga y cruzar los dedos.

Parte del problema nace antes de la primera línea: lo que no defines en la tarea lo decide el agente, y quizá nadie lo vea hasta que falle. Una especificación breve, con límites y criterios de aceptación, evita muchas de esas sorpresas y sirve después para comprobar el código.

## Lo que sí se puede automatizar

Si una máquina puede comprobarlo, que no lo compruebe una persona. La atención humana es el recurso escaso y no hay que gastarla en puntos y comas.

### Tests: el contrato con el agente

Unitarios, de integración o de extremo a extremo, los tests dejan por escrito qué debe hacer el código. La trampa está en que el agente escriba el código y también los tests. Si ha entendido mal el requisito, lo habrá entendido mal dos veces y todo saldrá en verde. Por eso los criterios de aceptación los valida una persona, y los cambios en tests existentes merecen más atención que el propio código.

### Hooks: que no dependa de la buena voluntad

Puedes escribir «pasa siempre el linter» en las instrucciones del agente, y casi siempre lo hará. Un [hook](https://code.claude.com/docs/en/hooks) es un comando que la herramienta ejecuta sola en un momento concreto, sin que lo decida el modelo. Por ejemplo, cuando el agente cree que ha terminado, pasa el lint y los tests y, si algo falla, le devuelve el error para que lo corrija.

Pero cualquiera puede desactivarlo en su máquina, así que no es la barrera definitiva. **El hook da feedback rápido; la integración continua tiene la última palabra.**

### Skills: una primera revisión que no se cansa

El linter no sabe si la PR cumple lo que se pedía. Un agente revisor puede dar una primera opinión, y con una [skill](https://code.claude.com/docs/en/skills), unas instrucciones reutilizables, todo el equipo usa los mismos criterios. Yo le pediría tres cosas: que compare la PR con lo que pedía la tarea, que señale los cambios que nadie ha pedido y que indique las tres partes que debe leer una persona. Esa última es mi favorita: en lugar de sustituirte, te dice dónde mirar.

**Un truco: no revises en la misma sesión en la que se programó.** Esa conversación está llena de los razonamientos que llevaron al código, y es fácil que el agente los dé por buenos. Abre una sesión nueva, para que juzgue el resultado y no las intenciones. La [documentación de Claude Code](https://code.claude.com/docs/en/best-practices) también lo recomienda. Aun así, no te fíes del todo: dos modelos parecidos pueden compartir los mismos puntos ciegos.

### La descripción de la PR: el porqué

El diff cuenta qué ha cambiado, pero no por qué. El agente puede redactar casi toda la descripción. Yo reservaría una parte para la persona:

```text
## En mis palabras (sin IA)
- Cómo funciona, en tres frases:
- Qué alternativa se descartó y por qué:
- Qué es lo primero que miraría si esto falla en producción:
```

Son cinco minutos. Si no sabes qué poner, todavía no entiendes el cambio.

### Documentación: para cuando nadie se acuerde

La PR explica un cambio. La documentación explica cómo encajan todos, y es lo que vas a buscar dentro de un año. Guarda en el repositorio, junto al código, un registro breve de decisiones y una visión general del sistema. El agente puede redactar buena parte, pero el porqué lo confirma una persona. Y ojo con dejarla caducar: una documentación desfasada engaña al compañero nuevo y también al agente, que se la creerá sin pestañear.

## ¿Obligamos a revisar?

Aquí se acaba lo fácil. GitHub puede impedir un merge sin aprobación, pero **se puede obligar a pulsar «Approve», no a entender**. Si obligas mal, consigues un «todo bien» a los doce segundos y una falsa sensación de control.

**A favor de obligar.** Un [análisis de 40.214 PRs](https://arxiv.org/html/2601.18749v1) de 2026 encontró que el 78 % de las PRs de agentes fusionadas las fusionó quien las había abierto, frente al 58 % de las humanas. Menos ojos independientes, justo cuando más código llega.

**En contra.** Siddhant Khare siguió durante 28 días [casi 67.000 PRs de agentes](https://siddhantkhare.com/writing/what-happens-after-an-agent-pull-request-merges) ya fusionadas. Las que había revisado una persona no acabaron claramente mejor que las demás, mientras que pasar la integración continua sí se asociaba con menos problemas. No demuestra que revisar no sirva, pero sugiere que aprobar no equivale a encontrar los fallos.

**Y luego está el atasco.** Un [estudio de Harvard con datos de 655 empresas](https://fion.ac/jellyfish.pdf) calcula que, un año después de adoptar agentes, se abren un 36 % más de PRs y el tiempo entre pedir la revisión y hacer merge crece un 56 %.

Ese cuello de botella suele tener nombre y apellidos: el ingeniero senior que revisa las PRs de los demás. Quien ha programado con el agente al menos ha seguido la tarea y puede revisar su propio código. El senior llega en frío, y ahora le llegan muchas más. Aun así, su mirada vale mucho: conoce el sistema y ve lo que el autor ya no ve. Por eso no lo quitaría de en medio. Le mandaría menos PRs, y mejor preparadas.

### Mi postura: obligar a las máquinas, confiar en las personas

Los checks automáticos son obligatorios para todos, sin excepciones. Las PRs importantes las revisa otra persona, pero porque el equipo lo ha acordado y no porque haya un candado en GitHub. Una aprobación forzada no garantiza que alguien haya entendido nada, y además reparte la culpa: si lo aprobaron dos, no es de nadie.

Addy Osmani llega a conclusiones parecidas en [Agentic Code Review](https://addyosmani.com/blog/agentic-code-review/): revisar según el riesgo, PRs pequeñas y una persona que responda de cada merge. Lo que yo añado es la pregunta incómoda: si esa revisión se impone o se acuerda.

Confiar no es desentenderse. Estos son los acuerdos que propondría al equipo:

1. **Ninguna tarea seria empieza sin especificación.** Aunque sean diez líneas.
2. **Quien hace merge responde del código.** «Lo hizo el agente» no es una respuesta. Si lleva tu nombre, tienes que poder explicarlo.
3. **«En mis palabras» es una costumbre, no un control.** Ningún bot bloquea la PR si falta. Sirve para comprobar que lo entiendes y para que el siguiente no empiece de cero.
4. **Las PRs importantes pasan por un senior.** Autenticación, pagos, datos personales, migraciones o cambios de arquitectura. Llegan con los checks en verde, revisadas por su autor y con las zonas de riesgo señaladas. Y mejor si se turnan varios.
5. **El resto se puede revisar después del merge.** Es el «Show» de [Ship / Show / Ask](https://www.martinfowler.com/articles/ship-show-ask.html): avisas, haces merge y la conversación sigue, sin parar a nadie.
6. **Las PRs deben poder leerse.** Pide al agente que divida el trabajo: nadie lee bien 3.000 líneas un viernes.

Todo junto, el camino de una PR queda así:

![Camino de una PR: especificas la tarea, el agente programa, un hook pasa lint y tests, la IA revisa en otra sesión, el autor lee y explica, pasa la integración continua y, si es importante, la revisa un senior antes del merge](/images/agent-code-pr-flow-es.webp)

Esto tiene un precio y prefiero decirlo. Habrá PRs que nadie más lea, y alguna saldrá mal. Por eso la confianza necesita una red: tests, cambios pequeños y una marcha atrás rápida. Si tu sector exige por normativa una segunda aprobación, se cumple y punto.

En aquel artículo de 2016 comparaba el código limpio con un cirujano que se lava las manos. Sigue valiendo: lo hace porque es un profesional, no porque alguien le vigile en el lavabo.

Para mí la línea roja es el *vibe coding*: aceptar código sin leerlo es una mala práctica. El agente puede escribirlo o puede revisar el tuyo, pero antes del merge tienes que haberlo leído y trabajado hasta que sea como si fuese tuyo. No hace falta que nadie te obligue. Sí hace falta que lo hagas.

## Cómo saber si funciona dentro de seis meses

El objetivo no era revisar más, sino que el código se siga entendiendo. Si confiamos en lugar de obligar, comprobarlo es todavía más importante:

- **La prueba del mes siguiente.** Elegid una PR al azar de hace un mes y que su responsable la explique en diez minutos, sin preparación. Si no puede, el fallo es del proceso y no suyo.
- **El segundo humano.** Para cada módulo crítico, ¿hay al menos dos personas capaces de modificarlo sin preguntarle al agente cómo funciona?
- **El miedo a tocar.** Si el equipo evita ciertas partes o todo depende de una persona, hay [deuda cognitiva](https://margaretstorey.com/blog/2026/02/09/cognitive-debt/), como la llama Margaret-Anne Storey.

Si algo de esto falla, toca hablarlo y cambiar los acuerdos, no medir a nadie por cuántos comentarios deja en las PRs.

Los agentes van a escribir cada vez más código, y me parece bien. Lo que no podemos delegar es saber qué hemos puesto en producción. ¿En tu equipo se obliga a revisar o se confía? Me interesa saber cómo lo estáis resolviendo.
