# Fila virtual en Go: tareas del MVP

Versión 2, 28/12/2026. Desglose para **3 personas y 15 días hábiles**.

Fuentes: «Fila virtual 3 - Nivel profesional.pdf» (referencias **§n**) y [PLAN.md](PLAN.md) (referencias **PLAN n**). Donde difieren vale el plan: orden de llegada en vez de sorteo, sin pagos, e inscripciones a actividades en vez de asientos.

## 1. Qué se entrega el día 15

Una persona entra a la página, toma un turno, ve cuánto le falta, pasa cuando le toca y se inscribe en una actividad. Mientras tanto, alguien del equipo controla la apertura con la API de administración y un tablero de métricas. Todo se levanta con un comando.

**El MVP está terminado cuando:**

| Aspecto | Condición |
|---|---|
| Funcionalidad | Las 5 invariantes de PLAN 1 tienen test automático y pasan en CI |
| Cupos | 0 inscripciones por encima del cupo y 0 duplicadas, también bajo carga |
| Acceso | 0 respuestas 2xx del sistema protegido sin pase válido |
| Turnos | p99 < 500 ms en el alta, con la carga de la sección 2 |
| Estado | La persona ve datos de menos de 5 s, más su intervalo de consulta |
| Admisión | Sesiones por encima del objetivo: < 2 % y por menos de 30 s |
| Fallas | Se recupera sola del reinicio del regulador y de Redis sin romper las invariantes 1 y 5 |
| Front-end | WCAG 2.2 AA, usable desde 360 px, todos los estados diseñados, Lighthouse ≥ 90 en móvil |

**Se posterga para después del MVP**, para que 3 personas terminen bien lo demás:

| Qué | Cómo se cubre en el MVP | Qué se pierde |
|---|---|---|
| Panel de operación (W-06) | API de administración y tablero de métricas | Operar requiere una persona técnica |
| Objetivo dinámico (C-04) | Objetivo fijo, medido en Q-05 y ajustable en vivo | Si el sistema protegido se degrada, hay que bajarlo a mano |
| Regulador de respaldo (C-05) | Uno solo, con reinicio automático y su estado en Redis | La fila no avanza durante el reinicio |
| Turno por cuenta | Límite de tasa. El cupo sigue protegido: una inscripción por persona y actividad | Una persona puede ocupar varios lugares en la fila |
| Réplica de Redis | Un solo Redis que confirma cada escritura en disco | Si se pierde el servidor o el disco, se pierde la fila |

**Queda fuera:** sorteo y pagos (descartados en PLAN 1), CDN, varias regiones, KMS, antibots de terceros y despliegue a producción. Se entregan imágenes y compose, no infraestructura.

## 2. Supuestos y decisiones a cerrar el día 1

**Base del cronograma:**

- 15 días **hábiles**.
- 3 personas a tiempo completo, una por rol:

| Rol | Se ocupa de |
|---|---|
| **BF**, backend de fila | Scripts de Redis, API de fila, integración del sistema de ejemplo, seguridad |
| **BP**, backend de plataforma | Ambiente, CI, conector, regulador, métricas, carga y fallas |
| **FE**, front-end | Diseño, sala de espera, inscripción, test de punta a punta y guías |

**Decisiones.** Si nadie las define el día 1, se avanza con la propuesta:

| # | Decisión | Propuesta |
|---|---|---|
| 1 | Carga a soportar | 100.000 personas y 2.000 sesiones (§2). Altas: 3.000/s durante 10 s. El PDF calcula 500/s, pero con sorteo; por orden de llegada el pico se concentra (§5) |
| 2 | ¿Se exige cuenta o número de socio para tomar turno? | No en el MVP. Si es obligatorio, hay que sumar cerca de 1 día y recortar otra cosa |
| 3 | ¿Una fila por apertura o por actividad? | Una por apertura |
| 4 | Tiempo para entrar cuando toca el turno | 2 min |
| 5 | Duración de la sesión y tope con latidos | 10 min, con tope de 20 min |
| 6 | ¿Puede volver a la fila quien ya usó su turno y terminó su sesión? | Sí, al final. PLAN 5 solo contempla al turno vencido |
| 7 | Tecnología del front-end | HTML, CSS y TypeScript sin framework: la sala debe pesar poco y servirse como archivo estático |

## 3. Cronograma

| Día | BF | BP | FE |
|---|---|---|---|
| 1 | B-01 | B-02 | W-01 |
| 2 | F-01 | B-03 | W-01 |
| 3 | F-01 | F-02 | W-02 |
| 4 | F-01 | I-01 | W-03 |
| 5 | F-03 | Q-01 | W-03 |
| 6 | F-03 | Q-01 | W-03 |
| 7 | F-04 | C-02 | W-04 |
| 8 | I-02 | C-01 | W-04 |
| 9 | I-02 | C-01 | W-05 |
| 10 | F-05 | C-03 | Q-02 |
| 11 | F-06 | Q-03 | W-07 |
| 12 | F-07 | Q-05 | W-07 |
| 13 | F-08 | Q-05 | Q-04 |
| 14 | *reserva* | Q-06 | *reserva* |
| 15 | Q-08 | Q-08 | Q-08 |

**Hitos**

| Hito | Día | Qué se puede mostrar |
|---|---|---|
| **1. Contratos y base** | 2 | Un clon limpio levanta y pasa CI. El front-end ya tiene los contratos para trabajar por su cuenta |
| **2. Recorrido completo** | 10 | Entrar, esperar, pasar e inscribirse, con un test automático de punta a punta |
| **3. Alcance cerrado** | 12 | Todo implementado. Desde acá, solo verificación, guías y correcciones |
| **4. MVP** | 15 | Ensayo general aprobado contra la tabla de la sección 1 |

**Camino crítico:** B-01 → F-01 → F-03 → F-04 → I-02 → Q-02. Un atraso en F-01 mueve el hito 2, así que conviene revisarla todos los días.

## 4. Tareas

Todas son necesarias para el MVP. La duración está en jornadas de una persona. Los números que faltan son tareas postergadas o unidas a otras.

### Base

#### B-01 · Contratos y decisiones
**BF · 1 día · Depende de: nada**

- Reunión corta de todo el equipo para cerrar la tabla de decisiones.
- Escribir `api/openapi.yaml` con las rutas de PLAN 3, los códigos de error y el formato de `estado.json`.
- Agregar lo que el plan no detalla: cambio de objetivo y aviso de cupos agotados.
- Incluir un ejemplo de cada respuesta y error: con ellos se simula la API en W-02.

**Lista cuando:** el equipo aprobó el contrato y las decisiones quedaron en PLAN.md.

#### B-02 · Esqueleto y ambiente local
**BP · 1 día · Depende de: nada**

- Módulo Go con la estructura de PLAN 3, configuración por variables de entorno, `slog` y apagado ordenado.
- Compose con Redis 8.2.13 (con AOF y `appendfsync always`) y PostgreSQL 18.7. Las imágenes todavía no se probaron.

**Lista cuando:** un clon limpio levanta con un comando en Windows, y cada servicio responde en `/healthz`.

#### B-03 · Integración continua
**BP · 1 día · Depende de: B-02**

- Lint, tests con `-race`, `govulncheck` y construcción de imágenes en cada pull request.
- `testcontainers-go` funcionando en CI.

**Lista cuando:** un test que falla bloquea el merge a `main`.

### Fila

#### F-01 · Scripts de Redis
**BF · 3 días · Depende de: B-01, B-02**

- `join`, `open`, `tick` y `claim` de §5 a §7, sin sorteo, más `rejoin`, latido y fin de sesión.
- Aplicar las correcciones 1, 4 y 6 de PLAN 5: reingreso, inicio de sesión guardado y hora de Redis. De la 5, solo guardar `objetivo` y `version` en Redis; la época del líder espera a que haya más de un regulador.
- Corregir además `claim.lua`: responde `OK` si la sesión figura en `activos`, aunque ya haya vencido y el regulador no la haya limpiado. Debe comparar el vencimiento.
- Vencimiento de las claves del evento después de cerrarlo.

**Lista cuando:** cada script tiene tests contra Redis real para todas sus respuestas, incluidos los reintentos.

#### F-02 · Firma del turno y del pase
**BP · 1 día · Depende de: B-01, B-02**

- Turno con HMAC y pase ES256 con `kid`, según §8. Algoritmo fijo en el código; `aud`, `evt` y `exp` obligatorios; `sid` ligado a la cookie.
- Verificación con varias claves públicas, para poder rotarlas.

**Lista cuando:** se rechazan pases alterados, vencidos, de otro evento, con otro algoritmo y usados desde otra cookie.

#### F-03 · API de fila
**BF · 2 días · Depende de: F-01, F-02**

- Turno, canje, reingreso y `estado.json`, servido desde una copia en memoria que se renueva cada segundo.
- El servidor recalcula siempre la posición; nunca confía en la que envía el navegador.
- Pase en cookie `HttpOnly; Secure; SameSite=Lax`. Caché según la corrección 8 de PLAN 5.

**Lista cuando:** repetir un alta devuelve el mismo turno, y las consultas de estado no generan lecturas adicionales en Redis.

#### F-04 · Latido y fin de sesión
**BF · 1 día · Depende de: F-03**

- El latido extiende la sesión y reemite el pase hasta el tope (correcciones 3 y 4). El fin libera el lugar al instante.

**Lista cuando:** ninguna sesión supera el tope, y un lugar liberado se vuelve a ofrecer en el ciclo siguiente.

#### F-05 · API de administración
**BF · 1 día · Depende de: F-03**

- Abrir, pausar, reanudar, agotar, cerrar y cambiar el objetivo.
- Acceso con credencial de operador en una red separada. Bitácora con quién, qué y cuándo.

**Lista cuando:** las transiciones inválidas se rechazan, cada acción queda en la bitácora y la ruta no es accesible desde el conector público.

#### F-06 · Límite de tasa
**BF · 1 día · Depende de: F-03**

- Límite en el alta, no basado solo en la IP: §11 advierte que castiga a las redes móviles.

**Lista cuando:** un cliente abusivo recibe 429 con `Retry-After`, y muchas personas detrás de una misma IP pueden tomar turno.

#### F-07 · Comportamiento sin Redis
**BF · 1 día · Depende de: F-04, C-01**

- Corrección 2: si Redis no responde, se acepta el pase con firma vigente y se registra; si responde que la sesión no está activa, se rechaza. Sin Redis no se admite a nadie nuevo.
- Usar los reintentos con espera que ya trae `go-redis`.
- Con `appendfsync always`, Redis guarda en disco antes de confirmar, así un reinicio no repite índices. El costo en velocidad se mide en Q-05.

**Lista cuando:** al reiniciar Redis con gente en la fila no se repite ninguna posición, y quienes ya habían entrado pueden inscribirse.

#### F-08 · Revisión de seguridad
**BF · 1 día · Depende de: F-05, F-06, C-01, I-02**

- Recorrer la tabla de amenazas de §11: acceso directo, pase copiado, token alterado, doble canje.
- Cabeceras de seguridad, CSP y ausencia de secretos en el repositorio y en los logs.

**Lista cuando:** cada amenaza aplicable tiene un test o una justificación escrita, y no quedan hallazgos graves.

### Conector y control

#### C-01 · Conector
**BP · 2 días · Depende de: F-02**

- Proxy en Go: con pase deja pasar, sin pase lleva a la sala y recuerda el destino.
- Sala, API de fila y sistema protegido bajo un mismo origen, para no pasar el pase por URL.

**Lista cuando:** ninguna ruta protegida responde 2xx sin pase, y el destino recordado no permite redirigir a otro sitio.

#### C-02 · Regulador
**BP · 1 día · Depende de: F-01**

- Ciclo de 1 s que ejecuta `tick.lua` con un objetivo fijo, y apertura a la hora programada.
- Una sola instancia, con reinicio automático y todo su estado en Redis. Si por error corren dos, `tick.lua` es atómico y el objetivo no se supera.

**Lista cuando:** en una simulación con 15 % de ausentes, activos más reservados nunca superan el objetivo vigente al admitir, y al matar el proceso la admisión se reanuda sola en menos de 10 s.

#### C-03 · Métricas y alertas
**BP · 1 día · Depende de: C-02, F-03**

- Prometheus y un tablero en el compose con fase, ocupación frente al objetivo, avance, largo de la fila y antigüedad del estado. Es la pantalla de quien opera la apertura.
- Cuatro alertas de §12: ocupación excedida, fila sin avance, estado viejo y accesos sin pase.

**Lista cuando:** cada alerta se disparó al menos una vez en una prueba.

### Sistema de ejemplo

#### I-01 · Inscripciones y cupos
**BP · 1 día · Depende de: B-02**

- `internal/enrollment`: migraciones, datos de prueba ficticios y la transacción atómica de PLAN 3.

**Lista cuando:** con miles de intentos simultáneos sobre un cupo chico, las inscripciones son exactamente el cupo y no hay duplicados.

#### I-02 · Integración con la fila
**BF · 2 días · Depende de: I-01, F-02, F-04**

- API de actividades e inscripción que valida el pase por segunda vez, sin confiar en el conector.
- Avisar el fin de sesión al terminar, y que se agotaron los cupos cuando ninguna actividad tiene lugar.

**Lista cuando:** llamar a la API sin pasar por el conector y sin pase se rechaza, y agotar los cupos cambia la fase de la fila.

### Front-end

#### W-01 · Diseño de la experiencia
**FE · 2 días · Depende de: nada**

- Recorrido completo en móvil y escritorio, con todos los estados de W-03 y W-04.
- Sistema visual: colores, tipografía, espaciado y componentes, con contraste AA.
- Textos claros: la fila da derecho a entrar, **no garantiza cupo**, y la página debe decirlo.

**Lista cuando:** el equipo aprobó las pantallas, incluidas las de error, y no queda ningún estado sin diseñar.

#### W-02 · Base del front-end
**FE · 1 día · Depende de: W-01, B-01**

- Estructura, componentes y cliente de la API con tipos generados del contrato.
- API simulada a partir de los ejemplos del contrato, con una herramienta existente.
- Nombre, logo, colores y textos configurables por evento, porque es una plantilla.

**Lista cuando:** se puede forzar cualquier respuesta o error sin el backend real, y cambiar la marca no requiere tocar código.

#### W-03 · Sala de espera
**FE · 3 días · Depende de: W-02**

- Toma de turno, personas por delante, espera estimada, progreso y hora de la última actualización.
- Consulta con el intervalo de §6: `limitar(espera / 10, 5, 60)` segundos, con dispersión de ±20 %. Descartar versiones viejas, para que la fila nunca parezca retroceder.
- Estados: fila aún no abierta, esperando, es tu turno, turno vencido, turno ya usado, pausada, agotada, cerrada, sin conexión y demasiados intentos.
- Aviso temprano cuando es poco probable alcanzar un cupo (§7).
- Recargar o cerrar la página no pierde el lugar.

**Lista cuando:** todos los estados funcionan contra la API simulada, y la página pesa menos de 100 KB comprimida.

#### W-04 · Inscripción
**FE · 2 días · Depende de: W-02, I-01**

- Lista de actividades con cupos, confirmación y comprobante en pantalla.
- Tiempo restante visible, aviso antes de vencer y latido solo mientras la persona está activa.
- Casos difíciles: el cupo se agota al confirmar, ya estaba inscripta, la sesión vence, doble clic.

**Lista cuando:** ningún error deja a la persona sin saber si quedó inscripta ni qué hacer después.

#### W-05 · Pestañas en segundo plano y reconexión
**FE · 1 día · Depende de: W-03, F-03**

- Los navegadores frenan los temporizadores de las pestañas ocultas y hay 2 min para entrar. Consultar al volver a la pestaña, cambiar el título y ofrecer una notificación opcional.
- Reintentos con espera creciente al perder la conexión, y varias pestañas con el mismo turno.

**Lista cuando:** en una prueba con la pestaña oculta, el aviso llega con tiempo para entrar.

#### W-07 · Accesibilidad y pulido
**FE · 2 días · Depende de: W-03, W-04, W-05**

- Teclado, lector de pantalla (con anuncios moderados, no en cada consulta), zoom al 200 % y movimiento reducido.
- Pruebas en Chrome, Safari y Firefox, con teléfonos reales y red lenta.

**Lista cuando:** se cumple la fila «Front-end» de la sección 1 y no hay errores en la consola.

### Calidad y cierre

#### Q-01 · Tests de invariantes
**BP · 2 días · Depende de: F-01**

- Tests concurrentes contra Redis real para las invariantes 2, 3 y 4: altas, canjes, ciclos y vencimientos mezclados.

**Lista cuando:** pasan 100 corridas seguidas con `-race`, y fallan si se rompe un script a propósito.

#### Q-02 · Recorrido de punta a punta
**FE · 1 día · Depende de: I-02, C-01, C-02, F-04, W-03, W-04**

- Test con navegador real en CI: recorrido normal, turno vencido con reingreso y acceso sin pase.

**Lista cuando:** corre en cada pull request sin fallas intermitentes. Cierra el hito 2.

#### Q-03 · Escenarios de carga
**BP · 1 día · Depende de: F-03, C-01**

- Escenarios con k6 en vez del `cmd/loadsim` propio de PLAN 3: altas, consultas de estado y recorrido completo con ausentes y reintentos.
- Verificación de cupos y posiciones al terminar cada corrida.
- Se reproducen los **ritmos** de pedidos, no 100.000 navegadores conectados a la vez.

**Lista cuando:** una corrida chica se repite con un comando e informa p50, p95, p99, errores e invariantes.

#### Q-04 · Guías de integración y operación
**FE · 1 día · Depende de: I-02, C-01, C-03, F-05**

- Integración: poner la fila delante de otro sistema, validar el pase, avisar el fin de sesión y configurar el evento. BF la revisa.
- Operación: guion de la apertura adaptado de §12, comandos de administración, cuándo bajar el objetivo y qué hacer ante cada alerta. BP la revisa.

**Lista cuando:** cada alerta tiene su acción, y otra persona pudo operar una apertura siguiendo solo la guía.

#### Q-05 · Prueba de carga y optimización
**BP · 2 días · Depende de: Q-03, C-03, F-06**

- Alta con el pico de la decisión 1; consultas a 5.000/s sostenidas y 10.000/s en la apertura (§2). Sin CDN, todo ese tráfico llega al servicio.
- Rampa del sistema de ejemplo hasta saturarlo; el objetivo inicial queda cerca del 70 % (§12).
- Medir, corregir el mayor cuello de botella y volver a medir. BF usa acá su reserva del día 14.

**Lista cuando:** se cumplen los números de la sección 1, o hay un informe con el límite real, su causa y el equipo usado.

#### Q-06 · Pruebas de falla
**BP · 1 día · Depende de: C-02, F-07**

- Con inscripciones en marcha: matar al regulador, reiniciar Redis, saturar PostgreSQL y reiniciar la API de fila.

**Lista cuando:** cada falla se recupera sola, o con un paso documentado, y las invariantes 1 y 5 se mantienen.

#### Q-08 · Ensayo general y entrega
**Todo el equipo · 1 día cada uno · Depende de: F-08, W-07, Q-02, Q-04, Q-05, Q-06**

- Apertura completa siguiendo la guía, desde un clon limpio y con carga simulada.
- README, versión etiquetada y lista de pendientes conocidos.

**Lista cuando:** se verificó cada fila de la sección 1 y quedó registrado el resultado.

## 5. Reglas de trabajo

Una tarea está terminada cuando cumple su «Lista cuando» y además:

- Otra persona del equipo la revisó y CI está en verde.
- Tiene tests de lo que puede fallar, no solo del caso normal.
- Lo que otro necesita saber para usarla quedó documentado.

Ramas cortas con pull requests chicos. Un cambio de contrato se avisa a todo el equipo antes de hacerlo.

## 6. Riesgos

| Riesgo | Cómo se atiende |
|---|---|
| Los scripts de Redis se atrasan | Revisión diaria hasta el día 4. El front-end avanza con la API simulada |
| La integración se posterga y falla al final | Hito 2 el día 10, con test automático desde ese momento |
| La carga supuesta no es la real | Confirmar la decisión 1. Q-05 informa el límite real |
| Una sola PC no alcanza para generar la carga | Reservar antes del día 11 una segunda máquina para k6 |
| Una persona toma varios turnos, a mano o con un programa | Límite de tasa. El turno por cuenta es lo primero a sumar después del MVP |
| Hay poca reserva: 2 de 45 jornadas | Decidir el día 10 si se recorta, no el día 13 |
| Una ausencia frena un rol entero | Cada pull request lo revisa alguien de otro rol, para que dos personas conozcan cada parte |

## 7. Si hay que recortar

El alcance ya está ajustado. Si aun así hay atrasos, en este orden:

1. **Aviso de baja probabilidad y notificación opcional** (W-03 y W-05): cerca de 1 día.
2. **Guía de integración** (Q-04): medio día. Queda la de operación.
3. **Marca configurable por evento** (W-02): cerca de medio día.

No se recortan los tests de invariantes, la prueba de carga, la revisión de seguridad ni W-07: son lo que distingue un MVP pulido de una demo.

**Después del MVP**, en este orden: turno por cuenta, panel de operación, objetivo dinámico, regulador de respaldo y réplica de Redis.
