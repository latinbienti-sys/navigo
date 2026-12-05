# Informe: Navigo, orientación vocacional gamificada para bachillerato en Venezuela

**Fecha:** 13 de noviembre de 2026 · actualizado el 4 de diciembre de 2026 (catálogo nacional, fase del teleférico, modelo DISC + Holland, minijuego DISC y marco científico)
**Ámbito:** liceos públicos y privados del estado Mérida, Venezuela
**Producto:** prototipo web interactivo «Navigo, la ruta de tu talento» (carpeta `navigo/`)

---

## 1. Rol y objetivo

Este informe está escrito desde el rol de especialista en orientación vocacional con experiencia en actividades gamificadas y metodologías ágiles. Su objetivo es **usar herramientas tecnológicas gamificadas que, a través del juego, capten los intereses, habilidades, valores y comportamientos de estudiantes de bachillerato**. Así los estudiantes descubren sus talentos y los asocian con oportunidades profesionales, tanto las que ya existen como las que están surgiendo.

## 2. Diagnóstico del contexto

- **El problema en Mérida.** La orientación vocacional se reduce casi siempre a tests de lápiz y papel y a charlas generales. Ninguno de los dos atiende de forma integral ni individual a cada estudiante. Además pesan la falta de información, la presión social (de la familia y de los amigos) y la dificultad para reconocer los propios talentos.
- **El mercado laboral venezolano.** La prensa nacional describe un mercado muy deteriorado. Muchos jóvenes combinan los estudios con emprendimientos, oficios técnicos y trabajo remoto, y algunos profesionales han migrado a oficios por los bajos salarios (El Diario, 2026). Un estudio de la UCAB recoge además la percepción de que las carreras largas no garantizan estabilidad, aunque el interés por ellas se recuperó levemente en 2025 (Crónica Uno / Diario de Los Andes, 2025).
- **Las tendencias globales.** El *Future of Jobs Report 2025* del Foro Económico Mundial estima que hacia 2030 se crearán 170 millones de empleos y se desplazarán 92 millones, con un saldo neto de 78 millones. Las habilidades que más crecen son la inteligencia artificial y el big data, las redes y la ciberseguridad y la alfabetización tecnológica. Les siguen el pensamiento creativo, la resiliencia, la flexibilidad y el aprendizaje continuo. La gestión ambiental entra por primera vez al top 10, y el 63 % de los empleadores señala la brecha de habilidades como su principal barrera.
- **Las competencias que pide el empleador.** La tesis de Carmona (ULA, 2022) muestra que las organizaciones de Mérida avanzan hacia una selección del talento basada en competencias. También recoge que cerca del 75 % del éxito laboral a largo plazo se asocia a habilidades blandas y que una habilidad técnica conserva su vigencia unos cinco años (Deloitte). La tesis cita además la **Gaceta Oficial N.º 38.924**, el Manual Descriptivo de Competencias Genéricas: trabajo en equipo, liderazgo, comunicación, adaptabilidad, iniciativa, autocontrol, pensamiento analítico, innovación y conciencia del deber social, entre otras.

**Conclusión del diagnóstico.** La orientación debe preparar al estudiante para hacer *trayectorias* y no solo para elegir *una carrera*. Eso exige que conozca sus intereses, valores y habilidades blandas, que maneje información actualizada sobre el mercado y que cuente con el acompañamiento de un experto.

## 3. Evidencia sobre la gamificación en la orientación vocacional

- **Aventúrate: la ruta vocacional** (Salinas, Chile, 2023) es el referente directo de este proyecto. Es una aplicación organizada en un mapa de paisajes nacionales. Cada nivel combina un test vocacional (Holland, CHASIDE o Kuder) con tres desafíos lúdicos (memoria, laberinto y sopa de letras), un reto final y estaciones informativas sobre carreras y el mercado laboral. El registro pide solo los datos mínimos (nombre, edad, hobbies y materias favoritas). Su contenido se diseñó con el modelo ADDIE y design thinking, y se validó con el modelo *UX Honeycomb* de Morville.
- **«Decidiendo mi futuro»** (Jalisco, México) fue una intervención gamificada para promover la madurez vocacional en bachillerato. Los estudiantes percibieron que su plan vocacional se iba construyendo y mostraron más motivación y participación. Hay que leer este resultado con cautela: la muestra fue de solo 16 estudiantes y no hubo grupo de control.
- **Balance de la evidencia.** Hay indicios consistentes de que la gamificación **aumenta la motivación y la participación**. En cambio, todavía falta evidencia experimental de que mejore la calidad de la decisión vocacional. Por eso Navigo se presenta como **un complemento del orientador, no como un sustituto**, y propone medirse con un diseño de pre y postest (ver la sección 7).

## 4. Propuesta: Navigo

Navigo es una ruta de juego por paisajes venezolanos. Cada estación capta una dimensión del estudiante:

| # | Estación (lugar) | Dimensión | Instrumento gamificado | Base teórica |
|---|---|---|---|---|
| 1 | Sierra Nevada de Mérida | Intereses | 30 cartas tipo *swipe* con 3 respuestas | Modelo RIASEC de Holland |
| 2 | Médanos de Coro | Habilidades | 5 minijuegos: memoria, lógica, verbal, cálculo y creatividad (usos de una tapara) | Desafíos de Aventúrate; pruebas de aptitud |
| 3 | Relámpago del Catatumbo | Comportamientos y habilidades blandas | 8 situaciones de juicio situacional (liceo y comunidad) | Competencias genéricas de la G.O. 38.924 (Carmona, 2022) |
| 4 | Salto Ángel, Canaima | Valores | 16 duelos por pares entre 8 valores laborales | Jerarquía de valores laborales |
| 5 | Tepuy Roraima | Estilo de comportamiento | Misión de rescate de 10 escenas con métricas implícitas | Evaluación basada en juego; modelo DISC (Marston) y estilos sociales (Merrill y Reid), cruzados con Holland |
| 6 | Laguna de Mucubají | Perfil DISC (medición directa) | Campamento de 12 momentos con elección forzada «más / menos» entre 4 acciones | Formato ipsativo del DISC clásico; validación multimétodo (Campbell y Fiske) |
| 7 | Archipiélago Los Roques | Información del mundo laboral | Tendencias, reto «¿Mito o realidad?» y explorador del catálogo nacional de 123 carreras | WEF 2025; contexto venezolano |
| 8 | Teleférico Mukumbarí | Decisiones, análisis, riesgo, equipo, liderazgo y habilidades blandas | Videojuego en tiempo real: operar la cabina en 4 tramos hasta 4.765 m | NOTECHS/CRM, conciencia situacional de Endsley, BART, CASEL |
| 9 | Pico Bolívar | Integración | Carta de navegación con perfil, afinidad con 123 carreras y un plan en *sprints* | Proyecto de vida (Savickas) y metodología ágil |

### 4.1 Expedición al tepuy: evaluación del estilo basada en juego

Esta estación capta **cómo actúa** el estudiante, además de lo que dice preferir. Lo hace con una misión narrativa: coordinar el rescate de unos científicos atrapados en el Roraima antes de que llegue la tormenta. Antes de empezar se le informa que se observará su forma de decidir, pero no qué opción corresponde a cada estilo.

**Modelo.** Se usan dos ejes de la tradición de los estilos sociales (Merrill y Reid): el **ritmo**, acelerado o pausado, y el **foco**, en las tareas o en las personas. De su combinación salen cuatro tendencias:

| Tendencia | Ejes | Estilo | Reto de crecimiento |
|---|---|---|---|
| Acción | Acelerado + tareas | Pionero | Escuchar y medir los riesgos |
| Conexión | Acelerado + personas | Inspirador | Aterrizar los detalles y cerrar lo que empieza |
| Calma | Pausado + personas | Guardián | Opinar y adaptarse a los cambios |
| Precisión | Pausado + tareas | Estratega | Decidir sin tener toda la información |

**Qué se registra (evidencias conductuales):**
1. **Elecciones** en 7 dilemas de 4 opciones, que se muestran en orden aleatorio. Cada opción suma puntos ocultos a una tendencia.
2. **Tiempo de decisión.** Se le descuenta un tiempo de lectura estimado de 22 ms por carácter y se toma la mediana. Si es menor de 3 s suma a Acción y Conexión; si es mayor de 7 s, a Precisión y Calma.
3. **Riesgo asumido.** Cuatro escenas tienen opciones con un nivel de riesgo entre 0 y 1 (por ejemplo, la grieta frente al sendero seguro).
4. **Reparto de 12 raciones** entre el propio equipo, los rescatados y una reserva. Mide la cooperación y la previsión.
5. **Consulta de la bitácora.** El botón 🔍 es opcional y registra la búsqueda de información.
6. **Cruce del río.** Es un juego de secuencias de memoria con errores posibles. Registra los fallos, los reintentos y si el estudiante se rinde, lo que da la persistencia.

**Resultados:**
- La distribución porcentual de las cuatro tendencias (suma 100 %), el estilo principal y el secundario.
- Un **mapa de cuadrantes** con la posición del estudiante.
- Cinco indicadores de 0 a 100: tolerancia al riesgo, cooperación, previsión, búsqueda de información y persistencia, además del ritmo en segundos.
- Un **índice de confianza** (alta, media o baja). Baja cuando la mitad o más de las decisiones se tomaron en menos de 2,5 s o cuando las dos tendencias principales difieren en menos de 5 puntos. En el panel del orientador esos casos aparecen señalados para revisarlos en la entrevista.

**Lectura DISC.** Los dos ejes coinciden con los del modelo DISC de Marston (1928), por lo que cada tendencia se interpreta también como una dimensión DISC: Acción = **D**ominancia, Conexión = **I**nfluencia, Calma = E**s**tabilidad y Precisión = **C**umplimiento. El estudiante recibe su código DISC (letra principal en mayúscula y secundaria en minúscula, p. ej. «Is»), el nombre de su combinación (Impulsor persuasivo, Ejecutor constante, Resolutor exigente, Consejero cercano, Comunicador analítico o Especialista confiable), la intensidad de las cuatro dimensiones, los ambientes donde se sentiría cómodo y cómo comunicarse con él.

**Campamento de la Laguna de Mucubají: medición directa del DISC.** Para no depender de una sola fuente, el perfil DISC se mide también con un minijuego propio. En 12 momentos de un campamento en el páramo (montar carpas, una discusión, la lluvia, un concurso, hablar en público, manejar el dinero del grupo), el estudiante ve cuatro acciones, una por dimensión, en orden aleatorio. Elige la que **más** haría y la que **menos** haría, el formato de elección forzada (ipsativo) del DISC clásico, que reduce la tendencia a responder lo socialmente deseable. El balance «más − menos» de cada dimensión va de −12 a +12. Se registra además el tiempo de respuesta y se marcan dos alertas: respuestas muy rápidas (mediana menor de 4 s) y perfil plano.

**Perfil DISC multimétodo.** El perfil final combina el autorreporte del Campamento (60 %) con la conducta observada en la Expedición (40 %) y calcula la **coincidencia entre ambos métodos** (alta, media o baja), siguiendo la lógica de validación convergente de Campbell y Fiske (1959). Una coincidencia baja no invalida el resultado: señala una diferencia entre cómo se ve el estudiante y cómo actúa, que es materia de la entrevista.

**Lectura integrada Holland + DISC.** El código RIASEC se compara con el perfil DISC usando afinidades orientativas (D con E y R; I con S, E y A; S con S y C; C con I, C y R). Las tres letras del código pesan 3, 2 y 1; una letra afín al estilo principal suma el doble de su peso y una afín solo al secundario suma su peso. Con 6 puntos o más la coherencia es alta, de 3 a 5 media y con menos de 3 baja. Una coherencia baja no se interpreta como error, sino como tema para la entrevista con el orientador. DISC describe comportamiento observable: es una guía de comunicación, no un diagnóstico clínico.

**Integración en la afinidad.** El estilo se traduce a una afinidad con las letras RIASEC: Acción con R, Precisión con I, Conexión con A, Conexión y Calma con S, Acción y Conexión con E, y Precisión y Calma con C. Pesa el 7 % en la afinidad con cada carrera.

**Cautelas.** La literatura sobre evaluaciones basadas en juego indica que mejoran la experiencia del participante, pero su validez predictiva es modesta y depende del modelo que las sustenta (Ramos-Villagrasa y Fernández-del-Río, 2023). Por eso el estilo es un insumo de conversación con poco peso en la recomendación, y su confiabilidad (test-retest) debe estudiarse en el piloto.

### 4.2 Fase final: operador del Teleférico Mukumbarí

La última fase es un videojuego en tiempo real que evalúa **cómo actúa el estudiante bajo presión**. Recorre el teleférico más alto del mundo en 4 tramos, de Barinitas (1.577 m) a Pico Espejo (4.765 m).

1. **Carga de suministros.** En 8 envíos sube cajas a una cabina con un límite de peso oculto (de 1 a 12). Es una tarea análoga al *Balloon Analogue Risk Task* (BART, Lejuez et al., 2002) y mide la propensión conductual al riesgo.
2. **Operación de la cabina.** Controla la velocidad con física de balanceo frente a ráfagas anunciadas, responde a la radio de las estaciones, informa a los pasajeros y toma 4 decisiones críticas con tiempo límite (viento, una pasajera con soroche, una vibración en la polea y una tormenta eléctrica). Puede consultar datos antes de decidir. Si el balanceo llega al máximo, hay parada de emergencia; tras dos paradas se activa un modo asistido para que todos puedan terminar.

| Criterio | Marco de referencia | Evidencias |
|---|---|---|
| Toma de decisiones | NOTECHS | Calidad de las 4 decisiones y respuesta a tiempo |
| Análisis | Conciencia situacional de Endsley (percepción, comprensión, proyección) | Reacción a las ráfagas, consulta de datos, frenado anticipado |
| Gestión del riesgo | Seguridad operacional | Paradas de emergencia, decisiones riesgosas, velocidad en ráfagas |
| Trabajo en equipo | NOTECHS / Crew Resource Management | Radio respondida y decisiones coordinadas con el equipo |
| Liderazgo | NOTECHS | Decisiones que asumen la coordinación y decidir a tiempo |
| Habilidades socioemocionales | CASEL | Avisos a pasajeros, bienestar final y autorregulación |

Al superar la prueba recibe una **licencia de operador** con estrellas, los 6 puntajes, su propensión al riesgo (prudente, equilibrada o audaz) y la tabla de evidencias registradas.

### 4.3 Marco científico de los análisis

| Qué se analiza | Teoría o método de referencia |
|---|---|
| Intereses vocacionales | RIASEC de Holland (1997); base del O*NET Interest Profiler |
| Aptitudes cognitivas | Modelo CHC (Cattell-Horn-Carroll) |
| Creatividad | Pensamiento divergente: usos alternativos de Guilford |
| Memoria visoespacial | Bloques de Corsi |
| Competencias blandas | Juicio situacional (SJT), G.O. 38.924 y marco CASEL |
| Valores de trabajo | Super y Schwartz; comparación por pares de Thurstone |
| Estilo de comportamiento | DISC de Marston (1928) y estilos sociales de Merrill y Reid |
| Perfil DISC directo | Inventario de elección forzada «más / menos»; validación convergente multimétodo (Campbell y Fiske, 1959) |
| Coherencia intereses–comportamiento | Cruce del código RIASEC con el perfil DISC |
| Evaluación mediante juego | Evidence-Centered Design (Mislevy) y evaluación encubierta (Shute) |
| Decisiones y trabajo bajo presión | NOTECHS / CRM; conciencia situacional de Endsley; BART |
| Proyecto de vida | Construcción de carrera de Savickas; Scrum y Kanban |

**Mecánicas de juego:** experiencia (XP), rangos náuticos (de Grumete a Almirante), insignias, desbloqueo progresivo de estaciones, retroalimentación inmediata, retos con tiempo, confeti y celebraciones, y compañeros de viaje de la fauna venezolana.

**Cómo se calcula la afinidad con cada carrera:** intereses RIASEC con pesos 3-2-1 sobre el código de la carrera (50 %), habilidades (20 %), valores (15 %), competencias blandas (8 %) y estilo de comportamiento (7 %). Los resultados se muestran como «rutas para explorar», no como un veredicto.

**Componente ágil:** el proyecto de vida se gestiona en *sprints* de 30 días con un tablero Kanban (Por hacer, Haciendo, Hecho). Las metas iniciales se generan a partir del perfil. Al cerrar un sprint se hace una «retrospectiva» que da XP e insignias.

**Acompañamiento experto:** el estudiante exporta su carta de navegación en un archivo JSON. El **panel del orientador** reúne las cartas del grupo, muestra la distribución de intereses dominantes y el promedio de competencias, sugiere talleres grupales y exporta un CSV.

**Privacidad:** se piden datos mínimos y todo queda en el dispositivo (localStorage). No hay servidor ni se envía información a internet. Esto es importante porque los usuarios son menores de edad.

## 5. Oportunidades profesionales incluidas

El catálogo nacional tiene **123 carreras** de universidades e institutos venezolanos, organizadas en 9 áreas: ciencias de la salud; ingeniería, arquitectura y tecnología; ciencias básicas; agro y ambiente; ciencias económicas y administrativas; ciencias sociales y jurídicas; educación; humanidades, artes y diseño; y seguridad, defensa y gestión de riesgos. Cada carrera indica las universidades (29 instituciones) y los estados donde se estudia, y el explorador permite buscar por nombre y filtrar por área y estado. Las carreras se clasifican como **emergentes**, **consolidadas** u **oficios técnicos**. Entre las emergentes están ciencia de datos, ciberseguridad, desarrollo de software, energías renovables, ingeniería ambiental, agroindustria, marketing digital, producción audiovisual y logística. Entre los consolidados, que tienen fuerte presencia en Mérida, están medicina, enfermería, educación, derecho, administración y turismo de montaña. Los oficios técnicos (electricidad, mecánica, refrigeración) se forman en el INCES.

Las instituciones de referencia son la Universidad de Los Andes (ULA), la UPT de Mérida «Kléber Ramírez» (programas nacionales de formación), la UNEFA, la UPEL y el INCES. *La oferta académica cambia: hay que validarla cada año con las universidades y con el Sistema Nacional de Ingreso (OPSU).*

## 6. Plan de implementación (ADDIE con sprints)

1. **Análisis (sprint 0):** validar con 2 o 3 liceos de Mérida y sus orientadores la lista de carreras, el lenguaje y las situaciones.
2. **Diseño:** ajustar los ítems con un panel de expertos (orientadores y psicólogos) y revisar la validez de contenido.
3. **Desarrollo:** iterar el prototipo actual en sprints de 2 semanas.
4. **Implementación:** hacer un piloto con 4.º y 5.º año en sesiones de 40 minutos en el laboratorio o con el teléfono, seguidas de una entrevista individual con el orientador.
5. **Evaluación:** aplicar un pretest y un postest de madurez vocacional, medir la usabilidad (SUS) y la satisfacción, y hacer seguimiento del plan de sprints a los 30 y 60 días.

## 7. Indicadores sugeridos

- El porcentaje de estudiantes que completa la ruta y su tiempo promedio.
- La variación en la autopercepción de claridad vocacional (antes y después).
- El número de metas cumplidas por sprint.
- La satisfacción del orientador con la información recibida.
- La consistencia de los resultados en una nueva aplicación a las 4 semanas (confiabilidad test-retest).

## 8. Limitaciones

Los minijuegos y las escalas son **instrumentos de exploración, no tests psicométricos estandarizados**. Antes de usarlos de forma institucional deben validarse con una población venezolana. Los datos del mercado laboral venezolano son escasos, por lo que se recomienda actualizar el catálogo con información local (gremios, cámaras, universidades).

## 9. Fuentes

- Carmona, W. (2022). *Modelo de selección del talento humano basado en las competencias laborales, Mérida-Venezuela.* ULA-CIDE.
- Salinas, M. (2023). *Aventúrate: la ruta vocacional.* Memoria de título, Diseño Gráfico, Santiago de Chile.
- República Bolivariana de Venezuela (2008). Gaceta Oficial N.º 38.924, Manual Descriptivo de Competencias Genéricas.
- World Economic Forum (2025). [Future of Jobs Report 2025](https://www.weforum.org/publications/the-future-of-jobs-report-2025/digest/) y [nota de prensa](https://www.weforum.org/media/future-of-jobs-report-2025-78-million-new-job-opportunities-by-2030-but-urgent-upskilling-needed-to-prepare-workforces/).
- [Gamificación como herramientas para promover la madurez vocacional en estudiantes de bachillerato (REDINED)](https://redined.educacion.gob.es/xmlui/handle/11162/257563).
- [El Diario (2025): bachilleres y carreras largas](https://eldiario.com/2025/07/23/bachilleres-egresados-escuelas-privadas-estudiar-carreras-largas/); [Diario de Los Andes: estudio UCAB](https://diariodelosandes.com/disminuye-el-numero-de-estudiantes-que-planea-emigrar-despues-de-graduarse-segun-estudio-de-la-ucab); [El Diario (2026): profesionales que cambian a oficios](https://eldiario.com/2026/04/20/cambio-carrera-profesionales-oficios-bajos-salarios/).
- Ramos-Villagrasa, P. J. y Fernández-del-Río, E. (2023). [Predictive validity, applicant reactions, and influence of personal characteristics of a gamefully designed assessment](https://journals.copmadrid.org/jwop/art/jwop2023a18). *Journal of Work and Organizational Psychology, 39*(3), 169-178.
- Marston, W. M. (1928). *Emotions of Normal People.* Kegan Paul.
- Campbell, D. T. y Fiske, D. W. (1959). Convergent and discriminant validation by the multitrait-multimethod matrix. *Psychological Bulletin, 56*(2), 81-105.
- Endsley, M. R. (1995). Toward a theory of situation awareness in dynamic systems. *Human Factors, 37*(1), 32-64.
- Lejuez, C. W. et al. (2002). Evaluation of a behavioral measure of risk taking: the Balloon Analogue Risk Task (BART). *Journal of Experimental Psychology: Applied, 8*(2), 75-84.
- Flin, R. et al. (2003). Development of the NOTECHS system for assessing pilots' CRM skills. *Human Factors and Aerospace Safety, 3*(2), 95-117.
- Savickas, M. L. (2005). The theory and practice of career construction. En *Career Development and Counseling.* Wiley.
- Merrill, D. W. y Reid, R. H. (1981). *Personal Styles & Effective Performance.* Chilton.
- Holland, J. L. (1997). *Making Vocational Choices.* PAR.
