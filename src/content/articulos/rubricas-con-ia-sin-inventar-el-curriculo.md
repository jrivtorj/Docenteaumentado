---
titulo: "Rúbricas con IA que no se inventan el currículo"
descripcion: "Una herramienta propia, en pruebas, en la que la IA concreta las rúbricas oficiales de Canarias para cada SA sin reescribir los criterios ni decidir qué se evalúa."
fechaPublicacion: 2026-12-03
autor: jose-david-rivero
tipo: laboratorio
evidencia: propuesta
temas: [evaluacion-rubricas-ia, ia-para-docentes]
necesidadesDocentes: [evaluacion, programacion]
etiquetas: [rúbricas, criterios de evaluación, situaciones de aprendizaje, rúbricas LOMLOE Canarias, herramienta propia, Matemáticas]
necesidad: "¿Cómo uso la IA para bajar las rúbricas oficiales a mi SA sin que reescriba los criterios ni decida por mí qué se evalúa?"
estado: publicado
fuentes:
  - titulo: Rúbricas LOMLOE de Educación Secundaria Obligatoria (Resolución de 15 de mayo de 2025, BOC n.º 107, de 2 de junio de 2025)
    url: https://www.gobiernodecanarias.org/educacion/web/secundaria/informacion/rubricas/rubricas-de-educacion-secundaria-obligatoria/
    editor: Consejería de Educación, Formación Profesional, Actividad Física y Deportes del Gobierno de Canarias
    fecha: 2 de junio de 2025
    consultado: 2026-12-03
  - titulo: Instrucciones de la Dirección General de Ordenación de las Enseñanzas, Inclusión e Innovación para la evaluación y calificación del alumnado (curso 2026/2027)
    url: https://www.gobiernodecanarias.org/cmsgob1/export/sites/educacion/web/_galerias/descargas/normativa-internas/20261006-instrucciones-evaluacion-calificacion-lomloe-26-27.pdf
    editor: Consejería de Educación, Formación Profesional, Actividad Física y Deportes del Gobierno de Canarias
    fecha: 6 de octubre de 2026
    consultado: 2026-11-03
---

Pedirle a un chat «hazme una rúbrica» es fácil. Conseguir una rúbrica que cite los criterios oficiales sin alterarlos, que se ajuste a lo que el alumnado hace de verdad en la situación de aprendizaje y que puedas defender ante una reclamación ya no lo es. Este es el planteamiento con el que estoy trabajando, y la herramienta que he construido para aplicarlo.

<div class="nota nota--clave">

- **Qué es:** una aplicación propia, en pruebas, que convierte una SA y las rúbricas oficiales de Canarias en un borrador de rúbrica analítica para esa SA.
- **Lo que hace la IA:** leer la SA, proponer qué tareas evidencian qué criterios y redactar descriptores concretos para cada nivel.
- **Lo que no hace:** escribir el texto de los criterios ni decidir qué se evalúa. Eso lo marca el docente en una matriz antes de generar nada.
- **Lo que no admite:** datos del alumnado. El texto de la SA se envía a un servicio externo de IA.

</div>

## El problema

Con la LOMLOE, la evaluación se apoya en los criterios de evaluación de cada materia, y en Canarias contamos además con rúbricas oficiales por criterio. El problema no es la falta de referencias, sino el trabajo de bajarlas a cada situación de aprendizaje: qué tarea concreta aporta evidencias de qué criterio, y cómo se ve cada nivel en *esta* tarea.

Cuando se delega eso en un chat de IA genérico aparecen tres fallos que se repiten:

- **Criterios reescritos.** El modelo parafrasea el criterio oficial, lo resume o inventa códigos que no existen.
- **Descriptores intercambiables.** «Excelente / bueno / regular» con adjetivos que cambian de grado pero no de conducta observable.
- **Desconexión con la tarea.** La rúbrica valdría para cualquier SA, así que no sirve para ninguna.

Si quieres hacerlo a mano con un asistente, tienes el procedimiento en [Cómo crear rúbricas con IA paso a paso](/articulos/rubricas-con-ia-paso-a-paso/) y la revisión final en [Cinco comprobaciones antes de usar una rúbrica hecha con IA](/articulos/cinco-comprobaciones-rubrica-hecha-con-ia/). La herramienta automatiza parte de ese trabajo, no lo sustituye.

## El planteamiento: la IA redacta, el docente decide

La idea de partida es repartir el trabajo según lo que cada parte hace bien. La IA es buena leyendo un documento largo y proponiendo redacciones; es mala respetando textos literales y no tiene criterio para decidir qué se evalúa. Así que la herramienta se construye sobre cuatro reglas:

1. **El texto del criterio nunca lo escribe la IA.** La aplicación copia el criterio oficial tal cual y descarta cualquier código que la IA proponga y no esté en la lista.
2. **La IA no parte de cero.** Recibe la rúbrica oficial de cada criterio y su tarea es *concretarla* para la SA, explicando en cada fila en qué se aparta de la referencia.
3. **El docente valida cada decisión intermedia.** Qué tareas son evaluables y qué criterios evidencia cada una se marca a mano en una matriz antes de generar nada.
4. **El resultado es un borrador editable.** Cada fila se puede corregir o regenerar, y una revisión automática señala términos vagos, puntuaciones y descriptores repetidos.

En otras palabras: la herramienta ahorra redacción, no juicio profesional.

## Cómo funciona, paso a paso

1. **Subes la situación de aprendizaje** en PDF, Word o texto. El texto se extrae en tu navegador y puedes revisarlo antes de enviarlo.
2. **Indicas los criterios.** Para Matemáticas de ESO (1.º, 2.º, 3.º, 4.º A y 4.º B) la aplicación ya trae los criterios y las rúbricas oficiales del curso. Para otras materias adjuntas el PDF del currículo: la IA localiza los criterios y la aplicación solo acepta los que aparecen literalmente en el documento.
3. **Revisas la matriz tareas–criterios.** La IA propone qué tareas son evaluables y qué criterios evidencia cada una, con su justificación. Además avisa de los desajustes que encuentra: criterios que figuran en la fundamentación pero que ninguna tarea evidencia, criterios que solo se evalúan por observación, productos sin definir. Tú marcas y desmarcas.
4. **Se genera la rúbrica analítica:** criterio × cuatro niveles (IN · SU/BI · NT · SB), sin puntuaciones, con descriptores que mantienen las mismas dimensiones observables de un nivel a otro.
5. **Exportas** a Word (horizontal, con colores por nivel), CSV para Excel o Sheets, PDF o un archivo de proyecto para retomarla otro día.

## Un ejemplo real

La SA «Las proporciones numéricas» (Matemáticas, 2.º ESO). Al revisar la matriz, antes de generar nada, la aplicación ya señaló varios desajustes de la propia SA: CE3.2 figura en la fundamentación curricular, pero ninguna actividad pide al alumnado plantear variantes de un problema; el apartado de productos está vacío; algunos criterios aparecen en el documento sin ninguna tarea que los evidencie. Esos avisos son, para mí, lo más útil de la herramienta: revelan problemas de la SA antes de llevarla al aula.

![Paso 3 de la aplicación, «Tareas y criterios que evidencian». Arriba, once avisos sobre fondo amarillo; el primero dice que CE3.2 figura en la fundamentación curricular de la SA, pero ninguna tarea pide plantear variantes de un problema; otros señalan que el apartado de productos está vacío, que las pruebas objetivas son demasiado genéricas para vincularlas a criterios y qué criterios quedan sin evidencia asignada. Debajo, el comienzo de la matriz: una fila por tarea, «Identificación de magnitudes proporcionales», con una casilla por criterio, de CE1.1 a CE9.2, y dos de ellas marcadas.](../../assets/articulos/rubricas-ia-matriz-tareas-criterios.png)

Con la matriz validada, la rúbrica oficial de CE2.1 gradúa con expresiones como «con limitaciones», «eficazmente» o «eficientemente». La aplicación las convierte en conductas que se pueden comprobar en la tarea de elegir entre ofertas de un folleto:

- *Insuficiente:* «Calcula el precio final de una o dos ofertas, pero no las lleva a una misma unidad de comparación, como el precio por kilo o por unidad. Elige por el precio total o por el porcentaje de descuento más alto, sin cálculos que lo sostengan. […]»
- *Sobresaliente:* «Calcula y compara todas las opciones, incluidas ofertas de distinto tipo, como 3×2, segunda unidad al 50 % o porcentaje directo. Justifica la elección y señala en qué condiciones cambiaría la opción más ventajosa, por ejemplo si no se necesitan todas las unidades. Comprueba la validez por otro camino y detecta ofertas engañosas, como dos descuentos sucesivos que no se suman.»

En cada fila, la aplicación explica también en qué se aparta de la rúbrica de referencia. En CE2.1, la rúbrica oficial menciona la controversia moral, que las tareas de esta SA apenas permiten evidenciar, y la fila lo dice en lugar de forzar un descriptor. No significa que deje de evaluarse: habrá que recogerlo en otra SA.

![Fila de CE2.1 en la rúbrica generada. A la izquierda, el texto oficial del criterio («Seleccionar las soluciones óptimas de un problema comprobando, interpretando y reflexionando sobre su validez…»), seguido de las dimensiones, las tareas, el instrumento y el comienzo de la relación con la rúbrica de referencia. A la derecha, cuatro columnas de colores con los descriptores de Insuficiente, Suficiente-Bien, Notable y Sobresaliente para la tarea de comparar ofertas de compra. El descriptor de Suficiente-Bien termina con «un descuento rebaja el precio y el IVA lo aumenta».](../../assets/articulos/rubricas-ia-fila-ce21.png)

Al final, la aplicación reúne sus observaciones para el docente: criterios que se han quedado fuera por no tener ninguna tarea marcada, criterios que solo se evalúan en parte y cómo evitar evaluar dos veces lo mismo con una misma tarea.

![Bloque «Observaciones para el docente» al final de la rúbrica. Diez avisos sobre fondo amarillo; entre ellos: criterios que no se incluyen por no tener ninguna tarea marcada, criterios que la fundamentación de la SA no recoge, criterios que solo pueden evaluarse en parte, una tarea que se usa para tres criterios y cómo evitar evaluar dos veces lo mismo, y una pauta para separar Suficiente de Bien según el desempeño se muestre con apoyos o con autonomía. Debajo, los botones para descargar Word, CSV y guardar o abrir el proyecto.](../../assets/articulos/rubricas-ia-observaciones.png)

El último aviso responde a lo que comento más abajo sobre los niveles: la rúbrica oficial agrupa Suficiente y Bien, y la aplicación propone un criterio para separarlos al calificar.

## Por qué encaja con la LOMLOE y el currículo canario

La herramienta no añade nada al marco normativo: lo hace más fácil de aplicar en cada SA. Se apoya en tres piezas:

- **Los criterios de evaluación como referente.** Con la LOMLOE, los criterios de evaluación de cada materia son el referente de la evaluación. Para Matemáticas, los criterios que usa la aplicación se han cotejado literalmente con el documento «Currículo LOMLOE Canarias ESO. Matemáticas».
- **Las rúbricas oficiales de Canarias.** La aplicación parte de las [rúbricas LOMLOE de ESO](https://www.gobiernodecanarias.org/educacion/web/secundaria/informacion/rubricas/rubricas-de-educacion-secundaria-obligatoria/) (Resolución de 15 de mayo de 2025, BOC n.º 107, de 2 de junio) y las concreta para la SA, pero no las sustituye.
- **Los niveles de la rúbrica.** Los cuatro niveles (Insuficiente, Suficiente-Bien, Notable y Sobresaliente) son los de las rúbricas oficiales, que agrupan Suficiente y Bien en un solo nivel. La calificación del criterio, en cambio, usa los cinco calificadores de la ESO, así que separar Suficiente de Bien sigue siendo una decisión del docente a la vista de las evidencias.

Tampoco hay puntuaciones, y es deliberado: las [instrucciones de evaluación de Canarias para 2026/27](/articulos/instrucciones-evaluacion-canarias-2026-27-ia/) no permiten que la calificación de un criterio salga de cálculos aritméticos ni que se ponderen los instrumentos.

Lo que la normativa no resuelve, y la herramienta tampoco, es la decisión pedagógica: qué se evalúa en cada SA y con qué instrumentos. Eso sigue en la programación del departamento.

## Limitaciones reales

Prefiero contarlas antes de que las descubras usando la herramienta:

- **Es un borrador, no una rúbrica terminada.** Si la SA solo enumera productos y no describe tareas, la IA tiene que inferirlas y los descriptores salen más genéricos. La calidad de la entrada condiciona la de la salida. Y conviene leerlo entero: en la fila de CE2.1 de la captura escribió «IVA» en lugar de IGIC, un detalle que solo detecta quien conoce el contexto.
- **Solo Matemáticas de ESO viene precargada.** Para otras materias depende de que el PDF del currículo tenga texto seleccionable. La comprobación literal garantiza que el criterio existe en el documento, pero no que sea del curso correcto: eso lo revisas tú.
- **Algunos descriptores oficiales se reconstruyeron a mano** porque el documento de origen mezclaba columnas en un salto de página (4.º A: CE5.1 y CE6.2; 3.º: CE2.1 y CE7.1). Conviene cotejarlos con el original.
- **Los PDF escaneados no se leen.** Hay que pegar el texto.
- **La revisión automática es un filtro de palabras**, no un juicio pedagógico. Detecta «a veces» o «adecuadamente»; no detecta un descriptor bien escrito pero mal enfocado.
- **El texto de la SA se envía a un servicio externo de IA** (Anthropic). La aplicación no necesita datos del alumnado y no deben incluirse. Antes de usarla en tu centro, comprueba si la Consejería o el centro exigen herramientas autorizadas. Lo explico con más detalle en [IA y protección de datos en el centro educativo](/articulos/proteccion-datos-ia-centros-educativos/).
- **Tiene un coste por uso**, porque cada rúbrica es una llamada a la API. En mi prueba, en diciembre de 2026, una rúbrica completa (análisis de la SA y redacción) costó unos 0,20 dólares.

<div class="nota nota--verificar">

La rúbrica que genera la aplicación es un borrador. Antes de usarla con el alumnado, coteja los criterios y los descriptores reconstruidos con las rúbricas oficiales y revisa cada fila con las [cinco comprobaciones](/articulos/cinco-comprobaciones-rubrica-hecha-con-ia/).

</div>

## Para terminar

La pregunta útil no es si la IA puede hacer rúbricas, sino en qué parte del proceso aporta sin quitarnos el control. Mi respuesta, por ahora, es esta: que lea, que proponga y que redacte; que no toque los criterios oficiales y que no decida qué se evalúa.

La herramienta está en pruebas y todavía no está abierta al público. Si eres docente y quieres probarla con una SA tuya, [escríbeme](/contacto/) y te envío un código de acceso cuando esté disponible.
