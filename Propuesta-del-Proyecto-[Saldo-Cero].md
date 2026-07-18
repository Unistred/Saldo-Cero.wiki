# Propuesta de Tema: Saldo Cero
**Asignatura:** Laboratorio y Programación - 5to Año  
**Institución:** Escuela Técnica N° 35 D.E. 18 "Ing. Eduardo Latzina"  
**Especialidad:** Computación  

## 👥 Integrantes del Grupo de Trabajo
* **Francisco Mallo** (Backend y Persistencia)
* **Joaquin Ivan Guzman Dubickas** (Gráficos y Pantallas)
* **Ignacio Palermo** (Mecánicas e Interacción)

---

## 1. Introducción
El presente proyecto final consiste en el diseño y desarrollo de **"Saldo Cero"**, un videojuego de un solo jugador interactivo enfocado en visibilizar y concientizar sobre la ludopatía en adolescentes, exponiendo cómo esta adicción afecta progresivamente la conducta, el carácter y el entorno socioemocional de las personas.

## 1.1 Objetivo
El objetivo de este proyecto es el desarrollo de un videojuego interactivo enfocado en la prevención de la ludopatía. El programa se diseñará como un simulador en dos dimensiones (2D) estilo *Top-Down* ambientado en un casino y entornos urbanos, donde el jugador controlará a un personaje cuyas decisiones e impactos en los juegos de azar afectarán directamente su saldo y su psicología. 

El proyecto será desarrollado utilizando el lenguaje de programación **Java (Versión 17 LTS)** en conjunto con el framework **LibGDX**, aprovechando sus capacidades bajo el paradigma de la Programación Orientada a Objetos (POO) e incluyendo una base de datos local con **SQLite** para la persistencia.

---

## 2. Alcance del Proyecto

El sistema estará diseñado bajo una arquitectura de estados dinámicos controlados por LibGDX, iniciando en una pantalla de Menú Principal (`MainMenuScreen`). Al comenzar, el software instanciará el entorno del casino en 2D, otorgando al usuario un capital económico inicial y una barra de estado que medirá cuantitativamente el nivel de cordura / adicción del personaje.

### 2.1 Alcance Mínimo (Obligatorio)
* **Estructura Temporal:** El juego se desarrollará a lo largo de un ciclo de 3 semanas (niveles). Cada cambio de semana implica un decremento automático en la estabilidad mental del personaje y un aumento en las deudas financieras.
* **Diseño del Protagonista:** Un joven de 16 años con una identidad visual inspirada en una versión madura del niño de FNAF 4 (estética descuidada y mirada fatigada), reflejando físicamente el avance de su adicción.
* **Catálogo de Juegos de Azar:** Implementación matemática y gráfica de 3 minijuegos clásicos:
  * **Blackjack:** Manejo de lógica de cartas y reglas de la banca.
  * **Ruleta:** Generador de apuestas por sectores, colores y números.
  * **Máquinas Tragamonedas / Slots:** Sistema de rodillos con aleatoriedad controlada.
* **Transición entre Niveles:** Pantallas intermedias de fundido a negro con párrafos descriptivos narrativos que resumen los hechos transcurridos.
* **Sistema de Degradación Estética:** El mapa alterará sus colores y mostrará anomalías visuales en las pantallas de los slots para representar la pérdida de cordura.
* **Implementación de Audio Base:** Integración de la clase `Music` para la reproducción en bucle de la banda sonora ambiental y la clase `Sound` para efectos de audio instantáneos (fichas, palancas, cartas).
* **Base de Datos SQL:** Inclusión de SQLite para registrar de manera persistente el saldo, el porcentaje de cordura y el historial analítico de apuestas.
* **Controles y Colisiones:** Movimiento en 4 direcciones (W, A, S, D / Flechas) utilizando delimitación de hitboxes rígidas con la clase `Rectangle` e `Intersector.overlaps()` para colisiones y triggers de interacción.
* **Interfaz de Usuario (HUD):** Interfaz fija (UI) que mostrará en texto plano el saldo actual de dinero y el porcentaje numérico de estabilidad mental restante.

### 2.2 Alcance Deseado (Objetivo Esperado)
* **Ampliación Temporal:** Extensión del ciclo narrativo completo a 5 semanas de juego.
* **Bifurcación Narrativa:** Inclusión de misiones secundarias opcionales ("Buscar un trabajo", "Ayudar a mamá con las compras") que impacten de manera directa en la obtención de un Final Bueno o un Final Malo.
* **Interfaz Avanzada:** Barras gráficas de estado que cambien de color dinámicamente y pantallas de balance financiero formal al finalizar la jornada.
* **Catálogo Expandido:** Variantes físicas avanzadas en máquinas slots y mesas de Póker con IA básica para oponentes.
* **Efectos de Ansiedad:** Vibración de la cámara (*Camera Shake*) cuando la cordura baje de un umbral crítico.
* **Base de Datos Avanzada:** Sistema completo de Guardado/Carga de partida (*Save/Load*) almacenando coordenadas X/Y, nivel de cordura y saldo actual.

---

## 3. Temas a Investigar
* **Aspectos Tecnológicos de Escenarios 2D:** Carga e interpretación dinámica de mapas en formato `.tmx` mediante `TmxMapLoader` y `OrthogonalTiledMapRenderer` de LibGDX.
* **Matemática y Algoritmia Aplicada al Azar:** Modelado de probabilidades y generadores pseudoaleatorios para representar la ventaja matemática de la banca.
* **Persistencia Local con SQL:** Configuración y conectividad JDBC con motores de bases de datos embebidos (SQLite) en Java para entornos de escritorio.
* **Sistemas de Colisiones en Entornos Top-Down:** Implementación de algoritmos geométricos bidimensionales con `Rectangle` e `Intersector.overlaps()` para hitboxes y disparadores (*triggers*).
* **Procesamiento de Audio:** Optimización de recursos de memoria RAM diferenciando el uso de `Music` (streaming de larga duración) y `Sound` (buffers de baja latencia para efectos rápidos).

---

## 4. Descripción de la Propuesta

### 4.1 Tácticas de Trabajo y Planificación por Etapas
El proyecto se organizará estratégicamente en 12 etapas secuenciales:
1. **Etapa 1:** Configuración del proyecto base en Java 17 LTS e integración de LibGDX mediante Gradle.
2. **Etapa 2:** Maquetación del Menú Principal y ciclo de vida de pantallas (*Screens*).
3. **Etapa 3:** Construcción del mapa urbano y casino 2D en *Tiled Map Editor* y delimitación de colisiones primarias.
4. **Etapa 4:** Implementación del movimiento en 4 direcciones y triggers de interacción.
5. **Etapa 5:** Desarrollo gráfico del HUD en tiempo real (saldo y cordura).
6. **Etapa 6:** Programación lógica del minijuego de Tragamonedas (Slots).
7. **Etapa 7:** Modelado lógico y matemático de la Ruleta.
8. **Etapa 8:** Programación del sistema lógico de juego de Blackjack.
9. **Etapa 9:** Estructuración del sistema narrativo progresivo por semanas.
10. **Etapa 10:** Vinculación JDBC con SQLite para guardado persistente y estadísticas.
11. **Etapa 11:** Adición de logros internos, finales alternativos y pistas de audio evolutivas.
12. **Etapa 12:** Pruebas globales, control de calidad y corrección minuciosa de errores.

### 4.2 División de Tareas
| Integrante | Especialidad | Responsabilidad Principal |
| :--- | :--- | :--- |
| **Francisco Mallo** | Backend y Persistencia | Desarrollo lógico de minijuegos de azar, algoritmos aleatorios e integración con SQL. |
| **Joaquin Ivan Guzman** | Gráficos y Pantallas | Maquetación en Tiled, gestión de Screens en LibGDX y renderizado de interfaces. |
| **Ignacio Palermo** | Mecánicas e Interacción | Programación de cajas de colisión, triggers, cuadros de diálogo y audio base. |

### 4.3 Estructura de la Historia Narrativa
* **Semana 1 (Viernes y Sábado - Introducción):** El protagonista es presionado por sus amigos del colegio para apostar. Ante la crisis de su hogar (su madre soltera pierde el empleo), utiliza sus ahorros de $10,000 para jugar online fingiendo su edad. Experimenta la "suerte del principiante", ganando una suma que distorsiona su noción del dinero. Su hogar denota vulnerabilidad económica (poca comida, facturas acumuladas).
* **Semana 2 (Viernes - Desarrollo):** El protagonista regresa buscando ganar más, pero se enfrenta a su primera racha de pérdidas destructivas. En un estado de desesperación, un prestamista del casino le ofrece efectivo con advertencias explícitas de consecuencias graves si no paga la semana entrante. Él acepta y oculta la realidad con mentiras a su madre.
* **Semana 3 (Domingo - Desenlace Trágico):** Con la presión de la deuda y avisos inminentes de cortes de servicios en casa, acude al casino para jugarse todo en un *All-In* y pierde absolutamente todo. Al regresar a pie bajo la lluvia, se encuentra con su casa forzada y destrozada; los cobradores del usurero han asesinado a su madre. El juego termina de forma cruda con el mensaje: *"Perdiste tu dinero, tu casa y tu familia. La casa siempre gana"*.

### 4.4 Valor Educativo del Final Crudo
El desenlace trágico de **"Saldo Cero"** está diseñado minuciosamente para actuar como un **choque pedagógico**. Al eliminar cualquier posibilidad de victoria económica dentro del alcance obligatorio, el juego rompe por completo la falsa ilusión de beneficio en los juegos de azar, cumpliendo así su rol didáctico como *Serious Game* y exponiendo el destino destructivo real que las adicciones generan en los lazos familiares, económicos y sociales de los jóvenes.