# Estructura del curso en Moodle — IA Total

## Esquema de cada sesión

Cada sesión es una sección de Moodle cuyo nombre es el tema de la sesión, escrito como pregunta:

| Sección | Nombre en Moodle |
|---|---|
| Sesión 1 | ¿Qué es la inteligencia artificial? |
| Sesión 2 | ¿Cómo pedirle ayuda a la IA? |
| Sesión 3 | ¿Cómo crea imágenes, audio y video la IA? |
| Sesión 4 | ¿Qué herramientas hay para crear video con IA? |
| Sesión 5 | ¿Cómo puede ayudarme la IA a estudiar? |
| Sesión 6 | ¿Cómo diseñar una solución con IA para mi comunidad? |

Dentro de cada sección van los mismos elementos y en este orden:

| Orden | Elemento | Tipo de recurso | Visible para estudiantes |
|---|---|---|---|
| 1 | Introducción a la sesión | Área de texto y medios | Sí |
| 2 | Video | URL | Sí |
| 3 | Presentación | Archivo (PDF) | Sí |
| 4 | Tareas individuales de la sesión, si las hay | Tarea | Sí |
| 5 | Plan de la sesión | Archivo (PDF) | No, oculto |

Los recursos ocultos, como el plan, quedan dentro de la misma sección: solo los ve el equipo docente. Las entregas del proyecto final (Avance 1, 2, 3…) no van en las sesiones: están todas en la sección Proyecto final.

Además de las secciones de cada sesión, el curso tiene dos secciones fijas al inicio: **General** y **Proyecto final**.

---

## General

| Elemento | Tipo | Configuración |
|---|---|---|
| Avisos | Foro de anuncios (viene creado) | Solo publica el equipo docente. Un aviso antes de cada sábado. |
| Foro de dudas | Foro, tipo «Foro para uso general» | Los estudiantes pueden abrir temas. |

---

## Proyecto final

> Los textos listos para copiar en Moodle (descripción de la sección, ficha, foro y tareas de avance) están en `moodle/seccion_proyecto_final.md`.

Esta sección reúne todo lo que los equipos entregan sobre su proyecto. Cada avance llena uno o más **bloques de la ficha del proyecto**. En la última sesión, el equipo docente descarga las entregas («Descargar todas las entregas» en cada tarea) y arma con esos bloques la versión final que se muestra a la comunidad en la Feria.

Antes de crear esta sección, arma los equipos en *Participantes → Grupos*: un grupo por equipo y un agrupamiento **«Equipos del proyecto»** que los incluya a todos.

| Orden | Elemento | Tipo | Configuración |
|---|---|---|---|
| 1 | Introducción | Área de texto y medios | Texto abajo. |
| 2 | Así será la ficha de su proyecto | Página | Los siete bloques, abajo. |
| 3 | Foro de mi equipo | Foro | *Modo de grupo:* grupos separados. *Agrupamiento:* Equipos del proyecto. |
| 4… | Avance 1, Avance 2, Avance 3… | Tarea, una por sesión | *Entrega en grupo:* sí. *Agrupamiento:* Equipos del proyecto. *Entrega:* texto en línea y archivos. *Fecha límite:* el día antes de la sesión siguiente. *Restricción de acceso:* visible desde el día de su sesión. |
| Último | Estado de los proyectos | Archivo o enlace a hoja de cálculo, **oculto** | Una fila por equipo y una columna por sesión: idea clara, en definición o sin avance. |

**Introducción:**

> En equipos de 4 o 5 personas, van a diseñar un proyecto que use inteligencia artificial para resolver un problema real de San Juan Bosco o de Morona Santiago, y lo presentarán a la comunidad en la Feria. Después de cada sesión, su equipo sube aquí un avance. Cada avance completa una parte de la ficha de su proyecto; al final, con todo lo que suban, armaremos la versión que verá la gente del pueblo. Si entrevistan a alguien, no suban su nombre, teléfono ni fotos sin su permiso.

**Así será la ficha de su proyecto:**

> | Bloque | Qué contiene |
> |---|---|
> | 1. Identidad | Nombre del proyecto, integrantes y logo. |
> | 2. El problema | Qué problema queremos resolver y a quién afecta. |
> | 3. Lo que averiguamos | Datos, entrevistas y observaciones, con su fuente. |
> | 4. Nuestra solución | Cómo ayuda la IA a resolver el problema. |
> | 5. Prototipo | Lo que construimos: modelo, chatbot o automatización, con capturas o enlace. |
> | 6. Imagen y video | Portada, reel y clips de video del proyecto. |
> | 7. Qué aprendimos | Qué funcionó, qué falta y cuál es el siguiente paso. |
>
> En cada avance, escriban el número del bloque antes de cada respuesta. Así todo queda ordenado.

**Avances y bloques:**

| Avance | Sesión | Bloques | Qué se sube |
|---|---|---|---|
| 1 | 1 | 1, 2 y 3 | Nombre provisional, problema e información recolectada. |
| 2 | 2 | 3 | Respuestas a las preguntas pendientes, con fuente. Opcional: podcast de NotebookLM en .mp3. |
| 3 | 3 | 1 y 6 | Logo, portada, locución y reel. |
| 4 | 4 | 1 a 4 y 6 | Ficha actualizada en clase y el mejor clip de video del proyecto, con su herramienta y prompt. |
| 5 | 5 | 3, 4 y 6 | Datos revisados con NotebookLM, preguntas de la Feria con respuesta e infografía o resumen en audio. |
| 6 | 6 | 2, 4 y 5 | En las tareas Problema, Solución y Prototipo: problema en una oración, solución elegida y primera versión. Además, las partes que le falten a cada grupo. |
| 7 | 7 | 5 | Prototipo funcionando: enlace, capturas o video corto. |
| 8 | 8 | 7 | Qué aprendimos y siguiente paso; textos finales revisados. |

Los avances 7 y 8 se detallan al planificar cada sesión.

**Instrucciones de Avance 1:**

> **Bloque 1.** Nombre provisional del proyecto e integrantes del equipo.
> **Bloque 2.** ¿Qué problema quieren resolver y a quién afecta?
> **Bloque 3.** ¿Qué información consiguieron (notas, datos, entrevistas, fotos de lugares) y de dónde salió cada dato?
>
> Quiten nombres y teléfonos de las personas entrevistadas.

La sesión 1 ya pasó, pero conviene crear esta tarea igual: así lo recolectado queda guardado para armar la ficha.

**Instrucciones de Avance 2:**

> **Bloque 3.** En la sesión 2, la IA les hizo preguntas sobre su proyecto. Escriban cada pregunta que quedó pendiente, lo que averiguaron y de dónde lo sacaron.
> Opcional: suban el podcast de NotebookLM descargado en .mp3.

El podcast se sube como archivo y no como enlace de NotebookLM: así nadie tiene que compartir su cuaderno ni su cuenta.

**Instrucciones de Avance 3:**

> **Bloque 1.** El logo del proyecto (imagen).
> **Bloque 6.** La portada (imagen), la locución (audio) y el reel de 30 segundos (video). En el texto, copien los prompts de la portada y el logo.
>
> Revisen que cada pieza diga «Hecho con IA» y que no aparezcan caras ni voces de personas reales.

Revisa el tamaño máximo de archivo del curso en Moodle: un reel de 30 segundos suele pesar entre 10 y 40 MB. Si el límite es menor, permite que suban el video a Google Drive y peguen el enlace en el texto, con acceso «cualquier persona con el enlace».

**Instrucciones de Avance 4** (se completa en clase, en la sesión 4):

> Completen o actualicen estos bloques de su ficha. Escriban el número del bloque antes de cada respuesta.
> **Bloque 1.** Nombre del proyecto, integrantes y logo.
> **Bloque 2.** Qué problema quieren resolver y a quién afecta.
> **Bloque 3.** Lo que averiguaron, con la fuente de cada dato.
> **Bloque 4.** Cómo podría ayudar la IA a resolver el problema, en tres o cuatro frases.
> **Bloque 6.** El mejor clip de video de la sesión, la herramienta con la que lo hicieron y el prompt que usaron.
>
> Indiquen qué partes hicieron con ayuda de la IA y no incluyan datos personales de las personas entrevistadas.

**Instrucciones de Avance 5** (se completa en clase, en la sesión 5):

> Completen estos bloques con ayuda del cuaderno de NotebookLM de su proyecto. Escriban el número del bloque antes de cada respuesta.
> **Bloque 3.** Lo que averiguaron, revisado: cada dato con su fuente. Corrijan o quiten los datos que no tengan de dónde salieron.
> **Bloque 4.** Tres preguntas que podría hacerles el público en la Feria, con sus respuestas.
> **Bloque 6.** La infografía (imagen) o el resumen en audio (.mp3) del proyecto, descargados de NotebookLM.
>
> Si les falta algún bloque de avances anteriores, complétenlo también. No suban nombres ni teléfonos de personas entrevistadas.

**Entregas de la sesión 6: Problema, Solución y Prototipo** (se comienzan en clase):

*Configuración:* crear la tarea **Prototipo** (texto en línea y archivos) junto a las demás tareas del proyecto. Comprobar que Problema, Solución y las otras tareas sigan abiertas y permitan cambiar lo entregado.

> Suban cada parte en la tarea que tiene ese nombre.
> **Problema.** La oración final del problema («[Persona] necesita una manera de… porque…») y a quién afecta.
> **Solución.** La idea que eligieron, por qué la eligieron y qué hace la IA en ella.
> **Prototipo.** La primera versión: las instrucciones que escribieron, un enlace o una captura, y una falla que encontraron y cómo la corrigieron.
>
> Revisen también qué otras partes le faltan a su grupo (Resumen, Imagen, Nombre, Portada, Demostración en video o Investigación) y complétenlas antes de la próxima sesión.
>
> Indiquen qué partes hicieron con ayuda de la IA. La entrevista que ensayaron con la IA no es un dato real: no la incluyan como fuente.

---|---|---|---|
| 1 | Introducción | Área de texto y medios | Texto abajo. |
| 2 | Foro de mi equipo | Foro | *Modo de grupo:* grupos separados. *Agrupamiento:* Equipos del proyecto. Cada equipo solo ve el suyo. |
| 3 | Estado de los proyectos | Archivo o enlace a hoja de cálculo, **oculto** | Una fila por equipo y una columna por sesión: idea clara, en definición o sin avance. |

**Introducción:**

> En equipos de 4 o 5 personas, van a diseñar un proyecto que use inteligencia artificial para resolver un problema real de San Juan Bosco o de Morona Santiago, y lo presentarán en la Feria Comunitaria. Cada sesión empieza con 2 minutos por equipo para contar cómo va el proyecto. Entre sesiones, suban en la tarea de avance lo que se les pide y usen el foro de su equipo para organizarse. Si entrevistan a alguien, no suban su nombre, teléfono ni fotos sin su permiso.

---

## ¿Qué es la inteligencia artificial? (sesión 1, ya publicada)

Ya tiene introducción, video, presentación y plan oculto. Su avance (Avance 1) está en la sección Proyecto final.


> **Antes de mantener publicada la presentación de la sesión 1:** tiene dos diapositivas «Mentimeter →» (después de «La IA en nuestra vida» y antes de «¿Qué aprendimos hoy?»). Conviene quitarlas o cambiarlas.

---

## ¿Cómo pedirle ayuda a la IA? (sesión 2)

| Orden | Elemento | Tipo | Configuración |
|---|---|---|---|
| 1 | Introducción | Área de texto y medios | Texto abajo. |
| 2 | Video: ¿cómo escribir un buen prompt? | URL | Ver criterios abajo. |
| 3 | Presentación de la sesión 2 | Archivo | `sesion2/presentation/presentation_2.pdf` |
| 4 | Tarea escolar con IA | Tarea | Individual. *Entrega:* texto en línea. *Fecha límite:* el día antes de la sesión 3. |
| 5 | Plan de la sesión 2 | Archivo, **oculto** | `sesion2/plan/plan_sesion_2.pdf` (incluye la lista de cotejo). |

**Introducción:**

> En esta sesión aprendemos a pedirle ayuda a la IA con claridad y a revisar lo que responde. Vamos a ver por qué una IA puede decir algo falso con total seguridad, a usar la fórmula de un buen prompt (rol, tarea, contexto, formato, tono y límite) y a practicarla en correos, documentos y hojas de cálculo. También probaremos herramientas como NotebookLM, Perplexity y Google Slides para avanzar en el proyecto final.
>
> **Para traer:** la información que su equipo recolectó para el proyecto.
>
> **Plantilla de la sesión:**
> Actúa como [rol]. Necesito que [tarea]. El contexto es [información clave]. El resultado debe estar en formato [correo / tabla / lista / informe]. Usa un tono [formal / amable / institucional / directo]. Limita la respuesta a [número de palabras / párrafos / puntos].

Dejé la plantilla en la introducción para que puedan copiarla después de clase sin abrir la presentación.

**Criterios para elegir el video:**
- En español y de menos de 8 minutos.
- Explica qué es un prompt y muestra la diferencia entre una petición vaga y una completa.
- Si es posible, menciona que la IA puede equivocarse y que hay que revisar.
- Es para ver antes o después de clase, no durante.

**Instrucciones de Tarea escolar con IA:**

> Usa una IA para preparar o mejorar una tarea real de esta semana, de cualquier materia. Responde aquí:
> 1. ¿Qué le pediste? Copia tu prompt.
> 2. ¿Qué cambiaste de lo que te respondió?
> 3. ¿Qué comprobaste y dónde?
>
> No pegues la tarea completa ni la respuesta larga de la IA: solo lo que se pide.


---

## ¿Cómo crea imágenes, audio y video la IA? (sesión 3)

| Orden | Elemento | Tipo | Configuración |
|---|---|---|---|
| 1 | Introducción | Área de texto y medios | Texto abajo. |
| 2 | Video: ¿cómo crea imágenes una IA? | URL | Ver criterios abajo. |
| 3 | Presentación de la sesión 3 | Archivo | `sesion3/presentation/presentation_3.pdf` |
| 4 | Mi imagen y uso responsable | Tarea | Individual. *Entrega:* texto en línea y un archivo de imagen. *Fecha límite:* el día antes de la sesión 4. |
| 5 | Plan de la sesión 3 | Archivo, **oculto** | `sesion3/plan/plan_sesion_3.pdf` (incluye la lista de cotejo). |

**Introducción:**

> En esta sesión la IA no solo escribe: también crea imágenes, voces y videos. Vamos a jugar a adivinar qué imágenes son reales y cuáles generadas, a entender cómo una IA pasa del ruido a una imagen y a usar una fórmula para pedir imágenes: sujeto, escena, estilo, encuadre, luz y color, y lo que hay que evitar. También convertiremos texto en voz y voz en texto, y cada equipo creará la portada, el logo, una locución y un reel de su proyecto.
>
> **Para traer:** el celular con la aplicación CapCut instalada (no hace falta crear cuenta) y una cuenta de Canva; se puede entrar con la cuenta de Google.
>
> **Fórmula para un prompt de imagen:**
> Sujeto + Escena + Estilo + Encuadre + Luz y color + Evita
> Ejemplo: «Un tucán sobre una rama junto a un río amazónico, ilustración plana, vista de cerca, luz de amanecer en tonos verdes y naranjas, sin texto».

**Criterios para elegir el video:**
- En español y de menos de 8 minutos.
- Explica de forma sencilla cómo una IA genera imágenes a partir de una descripción.
- Si es posible, muestra ejemplos de imágenes falsas o deepfakes y cómo reconocerlas.

**Instrucciones de Mi imagen y uso responsable:**

> 1. Sube tu mejor imagen de la clase y copia el prompt que usaste.
> 2. ¿Dónde publicarías esta imagen y cómo indicarías que la hizo una IA?
> 3. Piensa en un caso en el que usar una imagen, una voz o un video hecho con IA podría hacerle daño a alguien. ¿Qué harías para evitarlo?


---

## ¿Qué herramientas hay para crear video con IA? (sesión 4)

| Orden | Elemento | Tipo | Configuración |
|---|---|---|---|
| 1 | Introducción | Área de texto y medios | Texto abajo. |
| 2 | Video: ¿cómo crea video la IA? | URL | Ver criterios abajo. |
| 3 | Presentación de la sesión 4 | Archivo | `sesion4/presentation/presentation_4.pdf` |
| 4 | Plan de la sesión 4 | Archivo, **oculto** | `sesion4/plan/plan_sesion_4.pdf` (incluye la lista de cotejo). |

Esta sesión no tiene tarea individual. En clase, cada equipo completa la ficha del proyecto en la tarea Avance 4 de la sección Proyecto final. Después de la clase, conviene publicar aquí la foto de la tabla comparativa de herramientas que arma el grupo.

**Introducción:**

> En esta sesión vemos cómo crea video la IA, cómo reconocer un video falso y cómo escribir un prompt de video. Cada integrante de su equipo probará una herramienta distinta para hacer clips de su proyecto, y entre todos compararemos cuál conviene más con cuentas gratuitas. La última hora es para completar en Moodle la ficha del proyecto.
>
> **Para traer:** las notas y piezas de su proyecto (portada, logo, locución).
>
> **Fórmula para un prompt de video:**
> Sujeto + Acción + Escena + Cámara + Estilo + Duración

**Criterios para elegir el video:**
- En español y de menos de 8 minutos.
- Explica de forma sencilla cómo la IA genera video a partir de texto o imágenes.
- Si es posible, muestra cómo reconocer videos falsos.

---

## ¿Cómo puede ayudarme la IA a estudiar? (sesión 5)

| Orden | Elemento | Tipo | Configuración |
|---|---|---|---|
| 1 | Introducción | Área de texto y medios | Texto abajo. |
| 2 | Video: ¿cómo estudiar con NotebookLM? | URL | Ver criterios abajo. |
| 3 | Presentación de la sesión 5 | Archivo | `sesion5/presentation/presentation_5.pdf` |
| 4 | Plan de la sesión 5 | Archivo, **oculto** | `sesion5/plan/plan_sesion_5.pdf` (incluye la lista de cotejo). |

Esta sesión no tiene tarea individual. En clase, cada equipo sube el Avance 5 en la sección Proyecto final. Conviene publicar la introducción unos días antes, para que recuerden traer su material.

**Introducción:**

> En esta sesión aprendemos a usar la IA para estudiar. Con NotebookLM vamos a convertir sus apuntes en preguntas, tarjetas, cuestionarios y presentaciones, y a comprobar cada respuesta con su fuente. Al final, cada equipo usará la misma herramienta con la información de su proyecto.
>
> **Para traer:** el cuaderno, libro o guía de una materia en la que tengan una prueba próxima.

**Criterios para elegir el video:**
- En español y de menos de 8 minutos.
- Muestra cómo subir fuentes a NotebookLM y hacerle preguntas.
- Si es posible, muestra las tarjetas, el cuestionario o el resumen en audio.

---

## ¿Cómo diseñar una solución con IA para mi comunidad? (sesión 6)

| Orden | Elemento | Tipo | Configuración |
|---|---|---|---|
| 1 | Introducción | Área de texto y medios | Texto abajo. |
| 2 | Video: ¿qué es Design Thinking? | URL | Ver criterios abajo. |
| 3 | Presentación de la sesión 6 | Archivo | `sesion6/presentation/presentation_6.pdf` |
| 4 | Concurso navideño | Foro | *Tipo de foro:* «Foro para uso general». Sin modo de grupo, para que todos vean las imágenes. Un integrante publica por su equipo. Texto abajo. |
| 5 | Plan de la sesión 6 | Archivo, **oculto** | `sesion6/plan/plan_sesion_6.pdf` (incluye la lista de cotejo). |

Esta sesión no tiene tarea individual; el concurso navideño es por equipos. En clase, cada equipo actualiza Problema y Solución, sube su Prototipo y empieza a completar las partes que le faltan.

**Introducción:**

> En esta sesión diseñamos la solución de su proyecto con Design Thinking, una forma de resolver problemas que empieza por las personas. Vamos a entender a quién afecta el problema, escribirlo en una oración, buscar ideas, construir una primera versión y probarla. En cada paso veremos en qué ayuda la IA y qué les toca decidir a ustedes.
>
> **Para traer:** lo que han averiguado sobre su problema y lo que ya subieron a Moodle.

**Criterios para elegir el video:**
- En español y de menos de 6 minutos.
- Explica las cinco fases (empatizar, definir, idear, prototipar y evaluar) con un ejemplo sencillo.

**Descripción del foro Concurso navideño:**

> Cada equipo crea con IA una imagen que reúna tres cosas: un lugar reconocible de San Juan Bosco, la naturaleza del cantón y la Navidad. Un integrante publica **una sola imagen por equipo**, con el número del equipo en el título, el prompt que usaron y la herramienta (Gemini o ChatGPT).
>
> No se permiten caras de personas reales. Si suben una foto como referencia, que sea propia y sin personas.
>
> El jurado elige a los ganadores por los tres elementos, la creatividad, la calidad de la imagen y el prompt. Hay premio para el primer y el segundo lugar.

---

## Próximas sesiones

Cada sesión nueva lleva como nombre su tema en forma de pregunta y repite el esquema: introducción, video, presentación, tareas individuales y el plan oculto al final. Su avance del proyecto se agrega en la sección Proyecto final, según la tabla de avances.
