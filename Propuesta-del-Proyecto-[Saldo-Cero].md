# Propuesta de Tema: Saldo Cero

**Materia:** Laboratorio y Programación (5to año)  
**Institución:** Escuela Técnica N° 35 D.E. 18 "Ing. Eduardo Latzina" — Automotores y Computación  
**Fecha:** 29/06/2026  

---

## 👥 Integrantes del Grupo de Trabajo

* **Francisco Mallo**
* **Joaquín Iván Guzmán Dubickas**
* **Ignacio Palermo**

---

## 📋 Tabla de Contenidos

1. [Introducción](#1-introducción)
   1. [Objetivo](#11-objetivo)
   2. [Alcance](#12-alcance)
      * [Alcance Mínimo](#121-alcance-mínimo)
      * [Alcance Deseado (Objetivo Esperado)](#122-alcance-deseado-objetivo-esperado)
   3. [Temas a Investigar](#13-temas-a-investigar)
2. [Descripción de la Propuesta](#2-descripción-de-la-propuesta)
   1. [Tácticas de Trabajo y Planificación por Etapas](#21-tácticas-de-trabajo-y-planificación-por-etapas)
   2. [División de Tareas](#22-división-de-tareas)
   3. [Base de Datos SQL (Persistencia y Estructura)](#23-base-de-datos-sql-persistencia-y-estructura)
   4. [La Historia](#24-la-historia)
   5. [Aspectos Tecnológicos y Herramientas de Desarrollo](#25-aspectos-tecnológicos-y-herramientas-de-desarrollo)
3. [Aportes](#3-aportes)
4. [Aprobación](#4-aprobación)

---

## 1. Introducción

El presente proyecto final consiste en el diseño y desarrollo de **"Saldo Cero"**, un videojuego de un solo jugador interactivo enfocado en visibilizar y concientizar sobre la ludopatía en adolescentes, exponiendo cómo esta adicción afecta progresivamente la conducta, el carácter y el entorno socioemocional de las personas.

### 1.1. Objetivo
El objetivo de este proyecto final es el desarrollo de un videojuego interactivo enfocado en la prevención de la ludopatía. Para lograr este propósito, el programa se diseñará como un simulador en dos dimensiones (2D) estilo **Top-Down** ambientado en un casino y entornos urbanos, donde el jugador controlará a un personaje cuyas decisiones e impactos en los juegos de azar afectarán directamente su saldo y su psicología. 

El proyecto será desarrollado utilizando el lenguaje de programación **Java (Versión 17 LTS)** en conjunto con el framework **LibGDX (Versión 1.14.2)**, aprovechando sus capacidades para la gestión de gráficos, pantallas y lógicas de juego bajo el paradigma de la Programación Orientada a Objetos (POO). También incluiremos una base de datos con **SQLite** de manera local para guardar registros de la partida.

### 1.2. Alcance
El sistema estará diseñado bajo una arquitectura de estados dinámicos controlados por el framework LibGDX. El flujo inicial comenzará en una pantalla de Menú Principal (`MainMenuScreen`), que ofrecerá las opciones estándar de inicio y salida. Al iniciar la partida, el software instancia el entorno principal del casino en 2D, otorgando al usuario un capital económico inicial y una barra de estado que medirá de forma cuantitativa el nivel de cordura / adicción del personaje.

#### 1.2.1. Alcance Mínimo
Representa el núcleo funcional obligatorio para la aprobación del proyecto final:
* **Estructura Temporal:** El juego se desarrollará a lo largo de un ciclo de 3 semanas (niveles) que pueden estar ubicados en distintas semanas. Cada cambio de día implica un decremento automático en la estabilidad mental del personaje y un aumento en las deudas financieras.
* **Diseño y Degradación Visual del Protagonista:** El personaje principal será un joven de 16 años con una identidad visual inspirada en una versión madura del niño de FNAF 4 (*Five Nights at Freddy's 4*) (estética descuidada, mirada fatigada). Se implementará un sistema de degradación visual progresiva: a medida que transcurran los días/niveles y disminuya su cordura, el modelo (*sprite*) cambiará dinámicamente mostrándose cada vez más cansado, desgastado y demacrado. *(Al ser estilo Top-Down, el diseño se adaptará manteniendo este estilo artístico)*.
* **Catálogo de Juegos de Azar:** Implementación matemática y gráfica de un minijuego clásico:
  * **Máquinas Tragamonedas / Slots:** Sistema de rodillos con aleatoriedad controlada.
* **Transición Simple entre Niveles/Jornadas:** Pantalla intermedia en negro (*Fade-out* a una *Screen* de texto plano) que mostrará un breve párrafo descriptivo resumiendo los hechos transcurridos.
* **Implementación de Audio Base:**
  * Uso de la clase `Music` para la reproducción en bucle (*loop*) de la banda sonora ambiental del casino.
  * Uso de la clase `Sound` para la ejecución instantánea de efectos de audio de corta duración (fichas, palancas de slots).
* **Desenlace Narrativo Único:** El software culminará al finalizar la tercera semana con un evento *scripteado* que derivará en una pantalla final mostrando al protagonista en situación de calle tras sufrir el desalojo y el abandono familiar, cerrando con la sentencia: *"Perdiste tu dinero, tu casa y tu familia. La casa siempre gana."*
* **Indicadores en Pantalla (HUD):** Interfaz fija que mostrará en texto e indicadores simples el saldo actual de dinero y la estabilidad mental restante.
* **Base de Datos SQL:** Base de datos relacional local (SQLite) que funcionará como un sistema de registro analítico en tiempo real para auditar el comportamiento del jugador, almacenando el historial de apuestas, fluctuación de saldo y persistencia global de logros.
* **Mecánica de Movimiento e Interacción Básica:**
  * Controles en 4 direcciones mediante teclas W, A, S, D o flechas.
  * Cajas de colisión (`Rectangle`) aplicadas sobre el mapa de Tiled.
  * Zonas de acción (*Triggers*) en las entradas de los minijuegos activadas mediante la tecla `E`.

#### 1.2.2. Alcance Deseado (Objetivo Esperado)
Funcionalidades avanzadas a incorporar en caso de optimizar los tiempos de desarrollo:
* **Ampliación Temporal:** Extensión a un ciclo de 5 días (niveles) ubicados en distintas semanas.
* **Bifurcación Narrativa basada en Misiones Secundarias:** Misiones de redención vs. adicción que determinarán la obtención de un **Final Bueno** o un **Final Malo**.
* **Interfaz de Usuario (UI) Avanzada y Menús de Transición:** Barras gráficas dinámicas de color y pantallas de balance diario financiero al cierre de cada jornada.
* **Catálogo Expandido de Apuestas (10 Juegos):** 3 modelos de máquinas Slots, mesas de Póker con IA básica, minijuego de dados y BlackJack.
* **Filtros Gráficos y Efectos de Ansiedad:** Vibración de cámara (*Camera Shake*), anomalías visuales y distorsiones del mapa en tiempo real según la cordura del personaje.
* **Escenas de Transición Desarrolladas (Cutscenes):** Escenas narrativas y cinemáticas dinámicas interactivas.
* **Base de Datos Avanzada con Guardado de Partida (Save/Load):** Persistencia completa de la posición exacta $(x, y)$, cordura, saldo y jornada activa.

---

### 1.3. Temas a Investigar

* **Aspectos Tecnológicos de Escenarios 2D:** Carga e interpretación dinámica de mapas `.tmx` mediante `TmxMapLoader` y `OrthogonalTiledMapRenderer` de LibGDX.
* **Persistencia Local con SQL:** Configuración y conectividad JDBC con motores embebidos (SQLite) en Java.
* **Procesamiento y Gestión de Audio en LibGDX:** Uso de la clase `Music` (con 3 pistas evolutivas según el estado de ánimo/día) y clase `Sound` (para efectos inmediatos de recompensa o derrota).
* **Sistemas de Colisiones en Entornos Top-Down:** Delimitación de *hitboxes* con la clase `Rectangle` y detección de superposiciones en tiempo real con `Intersector.overlaps()`.

---

## 2. Descripción de la Propuesta

**"Saldo Cero"** es un videojuego educativo (*Serious Game*) en 2D con perspectiva Top-Down y estética pixel art. Su objetivo principal es concientizar sobre la ludopatía adolescente representando el deterioro paulatino del estado mental, finanzas y entorno social del protagonista.

### 2.1. Tácticas de Trabajo y Planificación por Etapas

El desarrollo se gestionará mediante las siguientes herramientas e hitos:
* **Control de Versiones:** Git y repositorio en **GitHub**.
* **Gestión de Proyecto:** **GitHub Projects** para la asignación y seguimiento de tareas/sprints.

#### Etapas Secuenciales de Desarrollo:
1. **Etapa 1:** Configuración del proyecto base en Java 17 LTS e integración de LibGDX mediante Gradle.
2. **Etapa 2:** Maquetación del Menú Principal y gestión del ciclo de vida de pantallas (`Screens`).
3. **Etapa 3:** Construcción del mapa urbano y casino 2D en Tiled Map Editor y delimitación de colisiones.
4. **Etapa 4:** Algoritmo de movimiento en 4 direcciones e interacción con *triggers*.
5. **Etapa 5:** Desarrollo del HUD para saldo y barra de cordura en tiempo real.
6. **Etapa 6:** Programación del sistema de juego de Slots.
7. **Etapa 7:** Estructuración del sistema narrativo integral por semanas lúdicas.
8. **Etapa 8:** Vinculación JDBC de la base de datos local SQLite.
9. **Etapa 9:** Sistema de logros internos, ramificaciones narrativas, audio y pulido técnico.
10. **Etapa 10:** Fase de pruebas, control de calidad y corrección de errores.

---

### 2.2. División de Tareas

| Integrante | Especialidad | Responsabilidad Principal |
| :--- | :--- | :--- |
| **Francisco Mallo** | Backend y Persistencia | Desarrollo lógico de minijuegos de azar, algoritmos aleatorios y la integración con la base de datos SQL. |
| **Joaquín Iván Guzmán Dubickas** | Gráficos y Pantallas | Maquetación de escenarios en Tiled, gestión de *Screens* en LibGDX y renderizado de interfaces/HUD. |
| **Ignacio Palermo** | Mecánicas e Interacción | Programación de cajas de colisión, disparadores de eventos (*triggers*), cuadros de diálogos y audio base. |

---

### 2.3. Base de Datos SQL (Persistencia y Estructura)

Se utilizará **SQLite** local mediante **JDBC** para evitar dependencias de servidores externos.

#### Esquema del Alcance Mínimo (Persistencia Analítica y Logros)

| Tabla | Atributos (PK / FK) | Propósito Técnico |
| :--- | :--- | :--- |
| `Jugador` | `id_jugador` (PK), `nombre_usuario`, `fecha_registro` | Almacena el perfil del usuario local para vincular sus sesiones. |
| `Registro_Jornadas` | `id_jornada` (PK), `id_jugador` (FK), `numero_dia`, `saldo_inicial`, `saldo_final`, `cordura_final`, `resultado` | Audita la progresión financiera, estabilidad mental y resultado al cierre de cada uno de los 3 días. |
| `Historial_Apuestas` | `id_apuesta` (PK), `id_jugador` (FK), `minijuego`, `monto_apostado`, `monto_ganado`, `saldo_resultante`, `cordura_resultante`, `timestamp` | Registro analítico en tiempo real de cada jugada realizada por el usuario. |
| `Logros_Desbloqueados` | `id_logro` (PK), `id_jugador` (FK), `tag_logro`, `fecha_desbloqueo` | Persiste los hitos alcanzados ("Primera deuda", "Saldo cero") independientemente de la sesión activa. |

* **Consultas SQL Implementadas:** `INSERT` (apuestas/logros), `UPDATE` (cierre de jornada), `SELECT` (carga de historial y logros).

#### Extensión para el Alcance Deseado (Save/Load)

| Tabla | Atributos (PK / FK) | Propósito Técnico |
| :--- | :--- | :--- |
| `Partidas_Guardadas` | `id_partida` (PK), `id_jugador` (FK), `posicion_x`, `posicion_y`, `pantalla_actual`, `saldo_actual`, `cordura_actual`, `jornada_actual`, `fecha_guardado` | Permite almacenar la posición exacta del personaje en coordenadas para reanudar desde el menú. |

---

### 2.4. La Historia

#### 📅 Semana 1; Día 1: Viernes (Introducción)
El protagonista asiste al colegio y sus amigos le cuentan que fueron al casino a apostar, impulsados por streamers. Lo desafían a ir afirmando que "es poco hombre" si no lo hace. Al regresar a su casa, se entera de que su madre soltera fue despedida de su trabajo. Desesperado por ayudar económica y socialmente, acepta ir esa noche al casino con sus ahorros de \$10.000. En su primera experiencia gana casi \$1.000.000, ganándose la admiración de sus amigos y sintiendo que encontró la solución para ayudar a su madre.

#### 📅 Semana 2; Día 2: Sábado (Caída)
Entusiasmado por seguir ganando, regresa al casino por la noche. Esta vez experimenta una racha de pérdidas consecutivas que merman rápidamente su capital. Al salir en estado de shock, un prestamista le ofrece dinero en efectivo con la advertencia de que debe devolverlo la semana siguiente bajo graves consecuencias. Acepta el trato impulsado por la desesperación. Al llegar a su casa, discute con su madre por llegar tarde y es castigado.

#### 📅 Semana 3; Día 3: Domingo (Saldo Cero)
Se despierta viendo un aviso de corte de luz y una nota de su madre indicando que salió a buscar trabajo. Con la presión del prestamista, va al casino y cae en un ciclo destructivo de pérdidas. En un acto desesperado realiza un *All-In* y pierde todo su capital (\$0). Al regresar a su hogar caminando bajo la lluvia, encuentra la puerta forzada, la casa destrozada y a su madre desaparecida. Un mensaje dejado por los cobradores dicta el desenlace final:  
> *"Perdiste tu dinero, tu casa y tu familia. La casa siempre gana."*

#### 🏚️ Detalles en el escenario (Ambiente)
* **La casa:** Heladera vieja con alimentos básicos, facturas acumuladas con avisos de vencimiento sobre la mesa, muebles desgastados y humedad en las paredes.
* **Rol de la madre soltera:** Cansancio visible por doble turno, ausencia justificada y pequeños sacrificios cotidianos.

---

### 2.5. Aspectos Tecnológicos y Herramientas de Desarrollo

* **Diseño y Gestión de Escenarios:** Tiled Map Editor (exportación `.tmx`), `TmxMapLoader` y `OrthogonalTiledMapRenderer`.
* **Módulo de Colisiones y Física 2D:** Implementación nativa con la clase `Rectangle` y detección mediante `Intersector.overlaps()`.

---

## 3. Aportes

* **Aporte Educativo y Social:** Enfoque como *Serious Game* enfocado en la prevención y concientización de la ludopatía en adolescentes, visibilizando cómo afecta el entorno familiar y psicológico.
* **Aporte Técnico:** Implementación de mecánicas respaldadas por bases de datos relacionales en tiempo real y arquitectura orientada a la persistencia de datos.

---

## 4. Aprobación

**Firma:** ___________________________  
**Aclaración:** _______________________  
**Fecha:** ____ / ____ / _________