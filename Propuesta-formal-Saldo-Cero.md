1 INTRODUCCIÓN
Objetivo del trabajo final. Descripción breve del programa a desarrollar Lenguaje a utilizar – Versión del lenguaje
El presente proyecto final consiste en el diseño y desarrollo de "Saldo Cero", un videojuego
de un solo jugador interactivo enfocado en visibilizar y concientizar sobre la ludopatía en
adolescentes, exponiendo cómo esta adicción afecta progresivamente la conducta, el
carácter y el entorno socioemocional de las personas.
Objetivo

El objetivo de este proyecto final es el desarrollo de un videojuego interactivo enfocado en la
prevención de la ludopatía. Para lograr este propósito, el programa se diseñará como un
simulador en dos dimensiones (2D) estilo Top-Down ambientado en un casino y entornos
urbanos, donde el jugador controlará a un personaje cuyas decisiones e impactos en los
juegos de azar afectarán directamente su saldo y su psicología. El proyecto será
desarrollado utilizando el lenguaje de programación Java (Versión 17 LTS) en conjunto con
el framework LibGDX, aprovechando sus capacidades para la gestión de gráficos, pantallas
y lógicas de juego bajo el paradigma de la Programación Orientada a Objetos (POO).

1.1 Alcance
Alcance del tema propuesto.
Se debe especificar el alcance del programa a desarrollar. Desde donde a donde abarca- Si tiene niveles (en
caso de los juegos)
El sistema estará diseñado bajo una arquitectura de estados dinámicos controlados por el framework
LibGDX. El flujo inicial comenzará en una pantalla de Menú Principal (MainMenuScreen), que
ofrecerá las opciones estándar de inicio y salida.. Al iniciar la partida, el software instanciará el
entorno principal del casino en dos dimensiones (2D), otorgando al usuario un capital económico
inicial y una barra de estado que medirá de forma cuantitativa el nivel de cordura / adicción del
personaje.
A continuación, se delimitan las metas de desarrollo divididas según la viabilidad del proyecto
técnico:
1.2.1. Alcance Mínimo
Representa el núcleo funcional obligatorio para la aprobación del proyecto final:
● Estructura Temporal: El juego se desarrollará a lo largo de un ciclo de 3 semanas
(niveles). Cada cambio de día implicará un decremento automático en la estabilidad mental
del personaje y un aumento en las deudas financieras.
● Diseño del Protagonista: El personaje principal será un joven de 16 años con una identidad
visual inspirada en una versión madura del niño de FNAF 4 (Videojuego: Five Nights at
Freddy’s 4) (estética descuidada, mirada fatigada), reflejando físicamente el avance de su
adicción.
El Niño del FNAF 4 (Five Nights at Freddy’s 4) usado como referencia.

Al ser estilo top down (Cámara arriba del personaje) no se va a ver como es el personaje, lo que va a
pasar es que nos vamos a basar en el estilo artístico de este.

● Catálogo de Juegos de Azar: Implementación matemática y gráfica de 3 minijuegos
oclásicos, priorizando los tres núcleos esenciales:
○ Blackjack (Manejo de lógica de cartas y reglas de la banca).
○ Ruleta (Generador de apuestas por sectores, colores y números).
○ Máquinas Tragamonedas / Slots (Sistema de rodillos con aleatoriedad controlada).
● Transición Simple entre Niveles/Jornadas: Al finalizar cada jornada, el paso a la siguiente
se resolverá únicamente mediante una pantalla intermedia en negro (Fade-out a una Screen
de texto plano) que mostrará un breve párrafo descriptivo resumiendo los hechos
transcurridos, evitando la sobrecarga de cinemáticas complejas o animaciones de mapas.
● Sistema de Degradación Estética y Alucinaciones: Modificación de los elementos visuales
(texturas). A medida que avanzan las semanas, el mapa alterará sus colores y mostrará
anomalías visuales (como distorsiones en las pantallas de los slots o elementos del entorno
transformándose en dinero) para representar la pérdida de cordura.
● Implementación de Audio Base: Integración de componentes sonoros nativos de LibGDX
diferenciados por su gestión de memoria:
○ Uso de la clase Music para la reproducción en bucle (loop) de la banda sonora
ambiental del casino sin sobrecargar la memoria RAM.
○ Uso de la clase Sound para la ejecución instantánea de efectos de audio de corta
duración (fichas, palancas de slots, reparto de cartas).

● Desenlace Narrativo Único: El software culminará al finalizar la tercera semana de forma
automática mediante un evento scripteado. El juego derivará en una pantalla final que
mostrará al protagonista en situación de calle, tras haber sufrido el desalojo de su hogar y el
abandono de su familia, cerrando con la sentencia: "Perdiste tu dinero, tu casa y tu familia.
La casa siempre gana".
● Indicadores en Pantalla: Una interfaz fija (UI) que mostrará en texto simple el saldo actual
de dinero y el porcentaje numérico de estabilidad mental restante.
● Base de Datos SQL: Inclusión obligatoria de una base de datos relacional local (SQLite). En
este alcance mínimo, la base de datos no se utilizará para guardar y reanudar el estado o
posición de la partida. En su lugar, funcionará estrictamente como un sistema de registro
analítico en tiempo real para auditar el comportamiento del jugador, almacenando el historial
detallado de apuestas en los minijuegos, la fluctuación del saldo económico y la persistencia
global del sistema de logros internos desvinculado de la sesión activa.

Mecánica de Movimiento e Interacción Básica:

● Controles: El jugador se moverá en 4 direcciones (arriba, abajo, izquierda, derecha) usando
las flechas del teclado o las teclas W, A, S, D.
● Cajas de Colisión (Rectangle): Se aplicarán rectángulos rígidos sobre las paredes del
mapa de Tiled para impedir que el personaje atraviese los límites del escenario.
● Zonas de Acción (Triggers): Se colocarán rectángulos invisibles en las entradas de los
minijuegos (Blackjack, Ruleta y Slots). Cuando el personaje se posicione sobre ellos y
presione la tecla E, se abrirá la pantalla de ese juego.
1.2.2. Alcance Deseado (Objetivo Esperado)
Funcionalidades avanzadas a incorporar en caso de optimizar los tiempos de desarrollo:
● Ampliación Temporal: Extensión de la progresión narrativa a un ciclo completo de 5 días
(niveles), permitiendo una transición de la adicción mucho más paulatina y orgánica.
● Bifurcación Narrativa basada en Misiones Secundarias:
○ Caminos de Historia Variables: El juego dejará de tener una historia única y lineal.
El destino del protagonista se dividirá en diferentes "ramas" (caminos narrativos)
según las acciones del usuario, pero en lugar de elegir respuestas en un diálogo, el
flujo cambiará según las misiones que el jugador decida completar o ignorar en el
mapa.
○ Misiones de Redención vs. Misiones de Adicción: Se habilitarán misiones
secundarias opcionales en momentos clave del día (por ejemplo: "Buscar un trabajo
de pocas horas", "Acompañar a tu mamá a hacer las compras para que no gaste
sola", o "Comprar los remedios que faltan en la casa").
○ Impacto directo en los Finales: El cumplimiento de estas misiones secundarias
será el requisito obligatorio para desbloquear el Final Bueno (lograr salir a tiempo de
la ludopatía). Si el jugador decide ignorar activamente estas misiones en el mapa
para usar el tiempo y el dinero yendo directamente al casino, el camino se cerrará,
gatillando de forma irreversible el Final Malo (el desalojo y el abandono familiar).

● Interfaz de Usuario (UI) Avanzada y Menús de Transición:
○ Barras Gráficas: Los indicadores de Cordura pasarán a ser barras de estado
visuales que cambiarán de color dinámicamente (de verde a rojo parpadeante) según
la gravedad de la adicción.
○ Pantallas de Balance Diario: Al finalizar cada jornada, se mostrará un informe
financiero completo detallando las deudas acumuladas, los gastos del hogar o el
dinero ahorrado gracias a las misiones cumplidas.
● Catálogo Expandido de Apuestas (10 Juegos):
○ Se añadirán variantes físicas avanzadas, como 3 modelos de máquinas Slots con
reglas únicas, mesas de Póker con inteligencia artificial básica para los oponentes, y
un minijuego de Dados interactivo.
● Filtros Gráficos y Efectos de Ansiedad:
○ Vibración de Cámara (Camera Shake): Cuando la variable de cordura baje de un
umbral crítico, la pantalla vibrará sutilmente al entrar al casino para representar
ataques de ansiedad o pánico.

● Escenas de Transición Desarrolladas (Cutscenes): Evolución de las pantallas de texto
plano hacia escenas narrativas copadas y cinemáticas dinámicas interactivas utilizando
sprites específicos, diálogos interactivos y efectos de audio contextuales para representar el
paso entre jornadas de manera inmersiva.
● Base de Datos Avanzada con Guardado de Partida (Save/Load): Ampliación del esquema
SQL para permitir la persistencia completa de la sesión del jugador (id_partida, coordenadas
x/y exactas en el mapa, nivel de cordura, saldo acumulado y jornada actual), permitiendo
reanudar partidas guardadas desde el menú principal.
● Sistema de Degradación Estética Avanzada y Alucinaciones: Modificación de los
elementos visuales del entorno. A medida que avanzan las semanas y baja la cordura, el
mapa alterará sus colores y mostrará anomalías visuales en tiempo real.
1.2.3. Temas a Investigar

● Aspectos Tecnológicos de Escenarios 2D: Carga e interpretación dinámica de
mapas en formato .tmx mediante TmxMapLoader y OrthogonalTiledMapRenderer de
LibGDX, optimizando los recursos gráficos y capas (layers) de diseño.
● Persistencia Local con SQL: Configuración y conectividad JDBC con motores de
bases de datos embebidos (SQLite) dentro del flujo de ejecución de aplicaciones de
escritorio en Java.
● Procesamiento y Gestión de Audio en LibGDX: Investigación del ciclo de vida y
optimización de memoria al instanciar recursos de audio mediante las clases Music
(para streaming de pistas de larga duración en segundo plano sin saturar la RAM) y
Sound (para la reproducción concurrente de efectos de sonido con baja latencia
mediante almacenamiento en buffer de hasta 1 MB).
● Sistemas de Colisiones en Entornos Top-Down: Análisis e implementación de
algoritmos de detección de colisiones geométricas bidimensionales. Estudio de la
clase Rectangle para la delimitación de hitboxes rígidas y el uso de
Intersector.overlaps() para el cálculo analítico de superposiciones en tiempo real,
bloqueando el paso del personaje ante obstáculos estructurales y activando
disparadores narrativos (triggers).

2 Descripción de la propuesta
En esta sección se describe cómo abordar el desarrollo del tema propuesto en base al alcance. Si se realizará
investigación, si se utilizarán módulos ya existentes .
2.1. Tácticas de Trabajo y Planificación por Etapas
Para lograr un desarrollo sistemático y asegurar el cumplimiento de los objetivos de "Saldo
Cero", el proyecto se organizará estratégicamente en las siguientes 12 etapas secuenciales:
● Etapa 1: Configuración del proyecto base en Java 17 LTS e integración del framework
LibGDX mediante Gradle.
● Etapa 2: Maquetación del Menú Principal, creación de la pantalla principal de juego y
la definición estructural del ciclo de vida de pantallas (Screens).
● Etapa 3: Construcción del diseño del mapa urbano y casino 2D Top-Down en Tiled
Map Editor, su carga en código y delimitación lógica de colisiones primarias.
● Etapa 4: Implementación del algoritmo de movimiento en 4 direcciones del personaje
principal y la interacción analítica mediante triggers con las zonas de acción.
● Etapa 5: Desarrollo gráfico del HUD fijo para renderizar los valores en tiempo real del
saldo disponible y la barra de cordura.
● Etapa 6: Programación e implementación lógica del minijuego de azar Tragamonedas
(Slots) con rodillos aleatorios.
● Etapa 7: Modelado lógico y matemático del minijuego de la Ruleta (apuestas a
colores y números).
● Etapa 8: Programación del sistema de juego de Blackjack (cálculo de puntuación de
naipes y decisiones de la banca).
● Etapa 9: Estructuración del sistema narrativo integral medido bajo el progreso formal
por semanas lúdicas.
● Etapa 10: Vinculación JDBC de la base de datos local SQL (SQLite) para el guardado
persistente del progreso, estadísticas y saldo económico.

● Etapa 11: Adición del sistema de logros internos, ramificaciones de finales narrativos,
integración de pistas de audio y un proceso global de pulido técnico.
● Etapa 12: Ejecución de fases de pruebas, control de calidad y corrección minuciosa
de errores.
2.2. División de Tareas
Integrante Especialidad Responsabilidad Principal
Francisco Mallo Backend y Persistencia Desarrollo lógico de
minijuegos de azar,
algoritmos aleatorios y la
integración con la base de
datos SQL.

Joaquin Ivan Guzman
Dubickas

Gráficos y Pantallas Maquetación de escenarios
en Tiled, gestión de Screens
en LibGDX y renderizado de
interfaces/HUD.

Ignacio Palermo Mecánicas e Interacción Programación de cajas de
colisión, disparadores de
eventos (triggers), cuadros de
diálogos y audio base.

2.3. Base de Datos SQL (Persistencia y Estructura)
Para cumplir con los requerimientos formales de la asignatura, el proyecto incorporará un
módulo obligatorio y dedicado a la persistencia mediante una base de datos relacional SQL.
Motor Seleccionado y Conectividad: El proyecto utilizará una base de datos SQLite local.
Al tratarse de un videojuego de escritorio autocontenido, este motor embebido evita la
necesidad de instalar servidores externos (como XAMPP/MySQL), almacenando toda la
información en un único archivo físico dentro del directorio del programa. La conexión entre
la lógica en Java y la base de datos se realizará mediante la API estándar JDBC (Java
Database Connectivity), utilizando patrones de diseño como DAO (Data Access Object)
para independizar las consultas SQL del ciclo de juego.
Carga y Guardado de Datos (Momentos del Ciclo de Vida):
● Carga Inicial: Al iniciar la aplicación y seleccionar "Continuar Partida" en el menú
principal, se ejecutará una consulta query para leer las tablas relacionales,
instanciando en memoria los valores de la sesión guardada. Si se elige "Nueva
Partida", se insertarán los valores por defecto ($10,000 de capital, 100% de cordura,
semana 1) y se limpiará el historial estadístico.
● Puntos de Guardado (Persistencia Activa): El juego realizará transacciones
automáticas de guardado (Auto-save) en tres instancias críticas: al finalizar cada
jornada o cambio de semana de la historia, al salir de cualquiera de los minijuegos de
azar hacia el mapa principal, y en el momento exacto en que el jugador desbloquee
un logro o interactúe con un punto de guardado manual en el mapa urbano.
Esquema de Tablas y Datos Mínimos Registrados:
Tabla SQL Campos / Atributos Principales Descripción del Propósito Técnico
Jugador id_jugador (PK), nombre,
ultima_conexion

Almacena el perfil único de usuario
del juego.

Tabla SQL Campos / Atributos Principales Descripción del Propósito Técnico
Partida id_partida (PK), id_jugador
(FK), saldo_actual,
semana_actual, nivel_cordura,
ultima_x, ultima_y

Registra las variables dinámicas de
estado del protagonista, incluyendo
deudas e incluso coordenadas en
el mapa 2D.

EstadisticasMinijue
gos

id_est (PK), id_partida (FK),
partidas_blackjack,
partidas_ruleta, partidas_slots,
ganancias_acumuladas,
perdidas_acumuladas

Mide cuantitativamente la actividad
dentro de los casinos para reflejar
analíticamente el nivel de adicción.

Logros id_logro (PK), id_partida (FK),
tag_logro, fecha_desbloqueo

Persiste los hitos alcanzados por el
usuario de forma asíncrona
("Primera deuda", "Saldo cero",
etc.).
Finales id_final (PK), id_partida (FK),
tipo_final_obtenido,
completado

Registra cuál de los desenlaces
narrativos (o secundarios del
alcance deseado) ha desbloqueado
el jugador.

2.4 La historia
Semana 1; Dia: Viernes ( Introduccion )
Comienza con nuestro protagonista yendo al colegio desde su casa. Al llegar, se encuentra
con sus amigos, quienes están hablando sobre lo buena que estuvo su juntada el día
anterior. El protagonista los saluda y les pregunta a dónde fueron, a lo que ellos responden
que fueron al casino a apostar. Él, sorprendido, les pregunta por qué y cómo lo hicieron,
además de que está mal.
Ellos le explican que siguen a varios streamers que apuestan en vivo, se divierten mucho y,
sobre todo, ganan plata. De la manera en la que lograron pasar al casino se las iban a
contar solo si él iba una vez y remata diciendo que seguro nunca iba a pasar ya que es
poco hombre. Al protagonista esto le duele porque siente que se está quedando cada vez
más afuera del grupo.
Termina el dia del colegio a paso muy lento para él y cuando llega a su casa se sienta a
merendar, solo en su casa ya que la mamá está trabajando todo el dia para mantenerlos
parecía que iba a ser un dia normal, hasta que la mama llega y cuando va a saludarla
empieza a llorar y él no entiende qué pasa entonces le pregunta
Protagonista - ¿Qué pasa mamá?
Madre del protagonista - Hijo me echaron del trabajo. va a ser muy difícil mantener los
gastos, hasta que encuentre trabajo de vuelta.

Luego de consolarla el hijo está pensando en una solución y lo que se le ocurre siendo el
único hombre de la casa es lo que le dijeron ese mismo día a la mañana. Luego de un rato
les dice a los chicos si puede ir con ellos al casino.
Semana: 1; Dia: Sabado
Llega el sábado por la noche y el protagonista va a la casa del amigo y se gasta lo último
que tenía en la SUBE y había tomado hasta lo último de sus ahorros($10000). Cuando llega
los amigos le dicen que pensaron que iba a cancelar y que no iba a estar a la altura cuando
lo dijo, y él dice que quería ver como era (le daba vergüenza decir que era por un problema
con ellos y económico). El protagonista pregunta cómo pueden entrar al casino y los amigos
le dicen que existe una aplicación en el celular en donde podes fingir tu documento para ser
más grande, le enseñan cómo instalar y el para usarla gasta un 1⁄4 de lo que tenía. Cuando
van para el casino sienten muchos nervios por que pase algo o alguien lo reconozca ya que
nunca había hecho algo así. Cuando van a entrar y le da el celular al de seguridad para que
vea su edad, ve como lo mira y piensa que lo van echar. El de seguridad le dice que entre.
Cuando entra juega 2 juegos distintos apostando la mitad de lo que tenía en cada uno y lo
raro es que ganó entre los dos 120 veces lo que tenía cuando llegó. El no lo podía creer y
los amigos aún menos cuando se van empiezan a festejar con él diciendo que era un genio
y que querían ser como él. Lo cual recarga su SUBE y va para su casa, la mamá lo estaba
esperando y le dice
Mamá - ¿Dónde estabas?
Protagonista - En lo de mati ma
la mama no le cree lo que dice pero no sospecha que hizo algo malo más que tomar algo
así que lo deja pasar enojada porque se preocupo
El hijo con casi $1.000.000 en la cuenta explotado de la felicidad por todo lo que había
recibido ese día por parte de sus amigos y sintiéndose servible para su mamá, planea como
redoblar ese dinero para su mama.

Semana 2; Dia Viernes
El protagonista va camino hacia el colegio y los chicos lo esperan diciendo que es el gran
día de la semana por que a la noche van para allá, durante todo el día. Nuestro protagonista
no ve la hora de ir para seguir ayudando a su mamá y seguir sintiéndose bien consigo
mismo. Al hacerse de noche van hacia allá y cuando entran, tras jugar varias veces, se
encuentra con su primera vez perdiendo, sintió como una estaca que se le clavaba en el
corazón, tenía toda la presión que lo veían y sintió que falló a todos y a él mismo, no
obstante él siguió hasta ganar. Cada vez se le iba más dinero hasta que en un momento
ganó, y en ese momento de ganar tuvo un momento de lucidez y se dio cuenta de que ya
no había nadie, que estaba él solo y que solo tenía un 1/4 de lo que tenía cuando había
llegado. Impactado por la situación, decide salir del casino y volverse a su casa.
Justo en la salida, desesperado y en shock por haber quedado con tan poco, se le acerca
un hombre que vio cómo perdió casi todo. Este sujeto le ofrece un "préstamo" de plata en
efectivo para que pueda recuperarse y seguir apostando, pero le advierte fríamente que se
lo tiene que devolver la próxima semana sin falta o habrán consecuencias muy graves para

él y su familia. El protagonista, queriendo tapar lo que perdió para ayudar a su mamá,
acepta el trato a ciegas y se lleva el dinero.
Al llegar a su casa, la mamá le empieza a gritar enojada preguntándole qué hace afuera,
qué estaba haciendo y por qué se fue diciendo que volvía temprano. Él le miente diciendo
"perdón, no me di cuenta, me quedé dormido de lo cansado que estaba". La madre le dice
que está castigado porque lo que hizo fue una falta de respeto a todo lo que ella le enseñó.
El protagonista se va a su cuarto a llorar porque perdió un montón de plata y también la
confianza de su mamá, pero internamente no quiere dejar de apostar porque todavía tiene
en la cabeza el plan de usar el dinero del prestamista para ayudarla.

Semana 3; Día: Domingo
El protagonista se despierta con la enorme presión de la deuda del prestamista. En la mesa
encuentra el aviso de corte de luz y la nota de su mamá avisando que salía a trabajar el
domingo.
Desesperado por conseguir la plata para pagarle al hombre del casino y recuperar la
confianza de su madre, viaja con lo último que le queda en la SUBE. Al llegar, entra en un
ciclo estresante de ganar y perder que lo altera por completo. Viéndose acorralado y sin
salida, decide jugarse todo en un All-In. pierde absolutamente todo, quedando en $0.
Vuelve a su casa caminando bajo la lluvia, aterrado por las amenazas del prestamista. Al
entrar, se encuentra con una escena horrorosa: la puerta está forzada, el living está
completamente destrozado y revuelto, y su mamá yace muerta en el piso.
En shock, se acerca temblando y nota que al lado del cuerpo hay un papel clavado o un
mensaje escrito por los cobradores del prestamista, dejando en claro que esa fue la
consecuencia por no pagar la deuda. El mensaje dice la sentencia final:
"Perdiste tu dinero, tu casa y tu familia. La casa siempre gana."

IDEAS
Quiero hacer un énfasis en la casa del protagonista quiero que sea casa de clase media
baja y que de alguna manera darse cuenta que no llegan sobrados a fin de mes y que la
mama es una madre soltera

Detalles en el escenario (La casa)
● La heladera: Podés mostrar que tiene pocos alimentos, quizás solo lo básico (leche,
fideos, arroz), o que hace un ruido fuerte y constante por ser vieja.

● Las cuentas: Una mesa cerca de la entrada con varias facturas de luz o gas
acumuladas, algunas con avisos de vencimiento.
● El mobiliario: Muebles desgastados, quizás un televisor de tubo o un modelo viejo,
y las paredes con humedad o pintura descascarada en alguna esquina.
El rol de la madre soltera
El cansancio visible: Podés describir que la mamá trabaja doble turno o llega a casa
tardísimo, visiblemente agotada pero intentando mantener la sonrisa para su hijo.
La ausencia justificada: El hecho de que no se diera cuenta de la hora a la que llegó
el protagonista en el Día 1 puede justificarse porque ella recién llegaba de trabajar o se
había quedado dormida de lo cansada que estaba.
Pequeños sacrificios: Un diálogo donde ella mencione que este mes no van a poder
comprar algo que el protagonista quería (unas zapatillas nuevas, por ejemplo), o verla
haciendo cuentas con una calculadora en la mesa de la cocina.

2.5 Aspectos Tecnológicos y Herramientas de Desarrollo
Para llevar a cabo la implementación del entorno gráfico, el diseño de los escenarios y la
interacción del personaje con el mapa, se integrarán las siguientes herramientas y
componentes técnicos al flujo de trabajo en Java y LibGDX:
● Diseño y Gestión de Escenarios (Mapas): Se utilizará Tiled Map Editor para el
diseño de los niveles. El software exportará los mapas en formato .tmx, los cuales
serán cargados e interpretados dinámicamente en el código mediante el módulo
TmxMapLoader y renderizados con OrthogonalTiledMapRenderer, optimizando
el consumo de recursos gráficos.
● Módulo de Colisiones y Física 2D: Al tratarse de un videojuego con perspectiva
Top-Down que no requiere simulaciones de gravedad complejas, se optará por una
solución nativa. Se emplearán las herramientas analíticas de la propia librería de
LibGDX, específicamente la clase Rectangle. Mediante este componente, se
definirán las hitboxes (cajas de colisión) tanto del protagonista como de los
obstáculos del entorno (paredes, mesas de Blackjack, máquinas Slots), utilizando el
método Intersector.overlaps() para detectar y resolver los bloqueos de
movimiento en tiempo real.

3 Aportes
En esta sección se enumeran las contribuciones que surgen a raíz del desarrollo del tema propuesto- Si se
aportará algo nuevo a lo ya existente – Si se realizará alguna mejora o es una idea innovadora.
El valor de "Saldo Cero" radica en su enfoque como Serious Game( aplicaciones
interactivas diseñadas con un propósito principal distinto al mero entretenimiento ) con un
fuerte componente educativo y de concientización social, alejándose del simple ocio. Se

complementa con elementos que añaden rejugabilidad técnica guardada en SQL como un
Sistema de Logros Internos ("Primera deuda contraída"), Easter Eggs Narrativos en los
entornos del casino (simulando los sutiles engaños de la distorsión del tiempo y espacio
reales) y Finales Ocultos humorísticos ante comportamientos extremos no previstos[cite: 1].

4 Aprobación
Esta deja constancia de la aceptación del tema propuesto.
Firma:
Aclaración:
Fecha: