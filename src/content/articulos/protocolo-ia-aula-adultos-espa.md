---
titulo: "Una propuesta de protocolo digital para trabajar con IA en el aula de adultos"
descripcion: "Un flujo en dos fases para preparar materiales de ESPA con IA y Gemini Notebook, aplicado en un CEPA, con sus límites: sin datos del alumnado y sin evaluar con IA."
fechaPublicacion: 2026-12-26
autor: laura-hernandez-javier
tipo: laboratorio
evidencia: experiencia
temas: [ia-para-docentes, ia-matematicas-ciencias]
necesidadesDocentes: [programacion]
etiquetas: [educación de personas adultas, ESPA, CEPA, Ámbito Científico-Tecnológico, Gemini Notebook, NotebookLM, Gemini, materiales didácticos, Canarias, protección de datos]
necesidad: "Doy clase en ESPA con poco tiempo de preparación: ¿cómo uso la IA para adaptar materiales sin perder rigor ni meter datos del alumnado?"
estado: publicado
seo:
  titulo: "Protocolo con IA para el aula de adultos (ESPA)"
fuentes:
  - titulo: Educación Secundaria para personas adultas, modalidad presencial (organización por niveles, módulos y ámbitos)
    url: https://www3.gobiernodecanarias.org/medusa/edublog/cepasancristobal/titulo-eso/titulo-de-eso-modalidad-presencial/
    editor: CEPA San Cristóbal de La Laguna (blog del centro)
    consultado: 2026-12-10
  - titulo: Guía sobre protección de datos personales en el ámbito educativo (PDF)
    url: https://www.aepd.es/guias/guia-proteccion-datos-ambito-educativo.pdf
    editor: Agencia Española de Protección de Datos
    fecha: noviembre de 2026
    consultado: 2026-12-03
  - titulo: Principios de uso de la inteligencia artificial en el entorno educativo
    url: https://www3.gobiernodecanarias.org/medusa/ecoescuela/gsuite/principio-uso-ia/
    editor: Ecoescuela 2.0, Consejería de Educación del Gobierno de Canarias
    fecha: publicados el 5 de noviembre de 2025; modificados el 1 de diciembre de 2025
    consultado: 2026-12-03
---

<div class="nota nota--clave">

- **Qué es:** un flujo de trabajo en dos fases para preparar materiales del Ámbito Científico-Tecnológico de ESPA con IA generativa y reutilizarlos en Gemini Notebook (antes NotebookLM).
- **Dónde se ha aplicado:** desde septiembre de 2026, en cuatro grupos de los módulos 1 y 3 de un CEPA de Canarias. No he medido el tiempo ahorrado ni el efecto en el aprendizaje.
- **Qué no hace:** no analiza trabajos ni exámenes del alumnado. La evaluación y el seguimiento son tarea de la docente.

</div>

## 1. Introducción

Quienes trabajamos en un Centro de Educación de Personas Adultas (CEPA) sabemos que nuestras aulas tienen una estructura poco conocida fuera de nuestro entorno. A diferencia de la secundaria ordinaria, organizada por cursos anuales y materias independientes, la Educación Secundaria para Personas Adultas (ESPA) se ordena en **cuatro módulos cuatrimestrales agrupados en dos niveles**: el Nivel I (módulos 1 y 2) equivale a 1.º y 2.º de ESO, y el Nivel II (módulos 3 y 4), a 3.º y 4.º, lo que permite titular en dos cursos académicos. Además, las materias no se imparten por separado, sino agrupadas en **tres ámbitos de conocimiento**. En mi caso, imparto el **Ámbito Científico-Tecnológico**, lo que implica moverme de forma integrada entre Biología, Química, Física, Matemáticas y Tecnología a lo largo de los distintos módulos.

A esta complejidad organizativa se suma el perfil de nuestro alumnado: personas adultas con responsabilidades laborales y familiares que llevan años lejos de las aulas. Llegan con mucha motivación, pero con muy poco tiempo. Por eso necesitan materiales claros y bien estructurados que no pierdan rigor curricular.

El principal obstáculo está en la preparación. Los materiales de base y los PDF institucionales suelen ser bloques de texto densos y poco visuales, y adaptarlos a distintos módulos y disciplinas consume muchas horas en tareas mecánicas: sintetizar contenidos, maquetar, diseñar actividades y esquemas. En este artículo propongo un **protocolo de trabajo digital** que combina la **inteligencia artificial generativa** y **Gemini Notebook** (la herramienta de Google que [hasta julio de 2026 se llamaba NotebookLM](/articulos/notebooklm-pasa-a-llamarse-gemini-notebook/)), con un objetivo concreto: reducir el tiempo de preparación de materiales sin rebajar la exigencia académica.

## 2. Metodología

El flujo de trabajo tiene dos fases complementarias. En la primera, la IA generativa me ayuda a **transformar los materiales**; en la segunda, los materiales ya revisados se **centralizan y reutilizan** en Gemini Notebook.

![Infografía «Protocolo de trabajo digital en ESPA». Fase 1, preparación de materiales: los apuntes originales del profesorado y los PDF curriculares entran en la IA generativa, que actúa como asistente de producción con instrucciones que fijan nivel, módulo, objetivo y formato. Salen tres productos: materiales adaptados y estructurados, baterías de actividades con solucionario, y esquemas visuales o mapas mudos. Fase 2, centralización y reutilización: todo pasa a Gemini Notebook, organizado en cuadernos propios para los módulos 1, 2, 3 y 4. Resultados observados: preparación de pruebas y refuerzos; accesibilidad y flexibilidad para el alumnado, con resúmenes en audio y guías de estudio; y recuperación de tiempo de aula para la atención individualizada.](../../assets/articulos/protocolo-ia-espa-infografia.jpeg)

*Infografía elaborada por la autora con ayuda de IA generativa (Gemini).*

### 2.1. Preparación de materiales

En lugar de delegar el criterio pedagógico en la herramienta, uso la IA como asistente técnico de producción, principalmente Gemini con la cuenta educativa de la Consejería. Siempre parto de los documentos curriculares o de mis propios apuntes. A partir de ellos, y con instrucciones que definen explícitamente el contexto (perfil del alumnado, módulo, finalidad del recurso y formato de salida), obtengo en pocos minutos un primer borrador de varios recursos:

- **Materiales adaptados y estructurados.** Versiones sintetizadas y visuales de los apuntes originales, listas para trabajar en el aula.
- **Baterías de actividades con solucionario.** Ejercicios variados (tablas para completar, preguntas de relación o casos aplicados) siempre con sus respuestas, lo que facilita la autocorrección cuando el alumnado repasa por su cuenta en casa.
- **Esquemas visuales de cierre.** Mapas conceptuales incompletos, en formato imagen, para que el alumnado los complete al terminar cada unidad.

Ninguno de estos recursos llega al aula sin pasar por mí. Compruebo los contenidos científicos, porque al sintetizar la IA simplifica en exceso o cambia matices; reviso el solucionario respuesta por respuesta, porque un solucionario con errores hace más daño que no tenerlo a quien estudia solo en casa; y repaso los rótulos de los esquemas en imagen, que es donde más errores aparecen.

También uso la IA en tareas de tutoría y evaluación que no necesitan datos del alumnado: estructurar pruebas escritas a partir de mis criterios o preparar plantillas de comunicaciones que después completo yo con los datos de cada persona. A la herramienta no le llega ningún nombre, nota ni dato personal.

### 2.2. Lo que no delego: el seguimiento del alumnado

Hay una tentación evidente: escanear trabajos, fichas y exámenes y pedir a la IA que compare la evolución de cada estudiante. No forma parte de este protocolo, por dos motivos.

El primero es legal. Los trabajos y exámenes son datos personales del alumnado, también cuando es adulto. La [guía de la Agencia Española de Protección de Datos sobre el ámbito educativo (2026)](/articulos/guia-aepd-proteccion-datos-ambito-educativo-2026/) no permite introducirlos en herramientas de IA de uso general, ni siquiera con cuenta personal, y para evaluar con IA exige una herramienta autorizada por la administración, una evaluación de impacto, información a las personas afectadas y supervisión humana real. Los [principios de uso de la IA de la Consejería](/articulos/gemini-notebook-alumnado-canarias/) (noviembre de 2025) van más allá: el uso de la IA no puede extenderse en ningún caso a la evaluación o calificación del alumnado.

El segundo es pedagógico. Saber en qué progresa cada estudiante y dónde se atasca es justo el conocimiento que necesito para atender a cada estudiante en clase; si lo delego, lo pierdo.

Donde la IA sí ayuda es antes: puede proponerme, a partir de los criterios de evaluación, una lista de cotejo o un registro de seguimiento que después aplico yo con el trabajo real de cada estudiante.

### 2.3. Centralización mediante Gemini Notebook

Una vez revisados y validados, todos los materiales adaptados, casos aplicados y esquemas se integran en **Gemini Notebook**, organizados en cuadernos independientes por módulo y materia. Así, las carpetas de archivos dispersos se sustituyen por una **base de conocimiento propia**: las respuestas y los nuevos contenidos se generan a partir de las fuentes que he subido y citan el pasaje del que salen.

Eso reduce los errores, pero no los elimina. Ceñirse a las fuentes no impide que la herramienta resuma mal, mezcle información de dos documentos o saque una conclusión que el texto no dice. Por eso lo que sale del cuaderno vuelve a pasar por mi revisión antes de llegar al alumnado.

## 3. Lo que he observado

Aplico este flujo de trabajo desde septiembre de 2026 en cuatro grupos de los módulos 1 y 3, y a partir de febrero lo extenderé a los módulos 2 y 4. No he medido el tiempo con rigor ni he recogido de forma sistemática la opinión del alumnado, así que lo que sigue es mi experiencia, no un resultado contrastado. Como estimación orientativa, en cursos anteriores dedicaba a preparar materiales el doble de tiempo o más que ahora.

Con esa cautela, veo mejoras en tres aspectos de mi trabajo diario, y creo que la dinámica es fácil de trasladar a otros compañeros y compañeras de adultos.

- **Preparación de pruebas y refuerzos.** Al preparar un examen, una prueba de recuperación o material de refuerzo ya no parto de cero: el cuaderno de Gemini Notebook me permite cruzar mis fuentes y generar variantes de preguntas en minutos, que después reviso y ajusto.
- **Accesibilidad y flexibilidad para el alumnado.** Las funciones de Gemini Notebook, como las guías de estudio o los resúmenes en audio, convierten el material escrito en recursos para escuchar con poco esfuerzo adicional. Para una persona adulta que se desplaza al trabajo o al centro, tener un repaso estructurado en audio sin que yo tenga que grabar ni editar pistas es una mejora real de la accesibilidad. Los audios y las guías los descargo y los subo al campus virtual; el alumnado no entra en el cuaderno. Antes de compartir un audio lo escucho entero: es contenido generado por IA y puede contener errores.
- **Menos carga mecánica y más tiempo de aula.** Automatizar la maquetación y el formato reduce la saturación administrativa y me deja más tiempo para la atención individual y la resolución de dudas en clase.

En cuanto al alumnado, lo que percibo es que valora sobre todo disponer de todos los recursos ordenados y asequibles, que le permiten comprender los contenidos sin recurrir a apoyos externos.

## 4. Conclusiones

La experiencia de aplicar esta dinámica en el aula de adultos me deja cuatro conclusiones que creo trasladables a otros contextos.

- **La sistematización frente a la improvisación.** La eficiencia no viene de consultas aisladas, sino de un protocolo fijo y replicable para cada situación de aprendizaje.
- **El valor de la fuente curada.** Trabajar solo sobre apuntes propios y validados favorece la coherencia entre lo que se explica en el aula, los recursos de estudio y los instrumentos de evaluación, siempre que revise lo que la herramienta genera a partir de ellos.
- **La tecnología al servicio de la atención personalizada.** Integrar la IA con un enfoque metodológico claro no sustituye la labor docente: libera tiempo de tareas repetitivas para reforzar el acompañamiento humano, decisivo en la Educación de Personas Adultas.
- **Los límites forman parte del protocolo.** Sin datos del alumnado en la IA, con revisión docente de todo lo que se genera y con la evaluación en manos de la profesora.
