# Fila virtual en Go: plan

Versión 2, 28/12/2026. Fuente: «Fila virtual 3 - Nivel profesional.pdf»; las referencias (§n) apuntan a sus secciones.

## 1. Qué se construye

Una plantilla reutilizable que ordena y dosifica el ingreso a un sistema cuando muchas personas llegan a la vez. El uso principal es la **apertura de inscripciones a actividades de polideportivos**: la fila evita que el sistema se sature a la hora de abrir.

**Decisiones tomadas**

| Tema | Decisión |
|---|---|
| Alcance | Plantilla reutilizable, no atada a un sistema concreto |
| Orden | **Por orden de llegada.** El sorteo previo queda descartado |
| Pagos | **Fuera del alcance.** No hay cobros, órdenes, reintegros ni conciliación |
| Lenguaje | Go |

**Invariantes.** Cada una se convierte en un test automático:

1. Una actividad nunca supera su cupo, y una persona no se inscribe dos veces en la misma. *Sin excepción.* Lo garantiza la base de datos, no la fila.
2. Un turno tiene una sola posición, y una posición se canjea a lo sumo una vez.
3. Quien llegó antes se habilita antes o en el mismo lote.
4. Sesiones activas más habilitaciones pendientes no superan el objetivo.
5. Ninguna inscripción se procesa sin pase válido. *Sin excepción.*

## 2. Qué cambia respecto del PDF

| Se elimina | Se reemplaza por |
|---|---|
| Permutación Feistel, semilla, `n_previa`, compromiso y revelación | Posición = índice de llegada |
| Cálculo de la posición en JavaScript | El navegador compara su índice con `atendiendo` |
| Asientos, retención de 8 min, outbox, conciliador | Inscripción atómica contra el cupo de la actividad |
| Proveedor de pagos y sus fallas | Nada |

**Lo que cuesta el orden de llegada (§5):** las altas se concentran en el instante en que abre la fila, y pesan la velocidad de conexión y la automatización. Se atenúa así:

- La fila abre antes que las inscripciones, con anticipación configurable. Los turnos se entregan por orden desde ese momento, y nadie pasa hasta la hora de inicio.
- El alta es la operación más liviana del sistema y tiene límite de tasa, no basado solo en la IP.
- El turno puede ligarse a una cuenta o número de socio, para que una persona no ocupe varios lugares.

## 3. Arquitectura

```text
Navegador ──> Conector (proxy Go) ── con pase ──> Sistema de inscripciones ──> PostgreSQL
                 │                                          │
                 │ sin pase                                 │ métricas
                 v                                          v
             Sala estática + API de fila ──> Redis <── Regulador (líder único, 1 s)
```

```text
cmd/
  queue-api/      turno, estado.json, canje, latido, fin de sesión
  regulator/      ciclo de admisión, objetivo dinámico, liderazgo
  gateway/        conector: verifica el pase y redirige
  demo/           inscripciones de ejemplo, reemplazable
  loadsim/        clientes simulados
internal/
  queue/          fases, reglas y scripts Lua
  admission/      objetivo dinámico, sin E/S
  pass/           firma y verificación del pase
  enrollment/     cupos e inscripciones del ejemplo
web/waiting-room/ página estática
deploy/           compose para desarrollo
```

- **Reutilización:** un sistema existente se integra poniendo el proxy delante, validando el pase en su API y avisando el fin de sesión. `demo` y `enrollment` son un ejemplo; la fila no depende de ellos.
- **CDN opcional:** el conector y `estado.json` funcionan sin ella. Se agrega si el volumen lo pide.
- **Sin publicador separado:** `queue-api` sirve `estado.json` desde una copia en memoria que se renueva cada segundo.

**Fases:** `PREVIA` (se entregan turnos, nadie entra) → `ABIERTA` → `AGOTADA` → `CERRADA`, con `PAUSADA` como desvío manual.

### API inicial

| Ruta | Función |
|---|---|
| `POST /v1/eventos/{evento}/turnos` | Alta idempotente, devuelve el turno firmado |
| `GET /estado/{evento}.json` | Estado común, cacheable 2 s |
| `POST /v1/eventos/{evento}/canje` | Turno por pase: `OK`, `ESPERA`, `VENCIDO`, `USADO` |
| `POST /v1/eventos/{evento}/reingreso` | Nuevo turno al final para quien venció |
| `POST /v1/sesiones/latido` y `/fin` | Extiende o libera el lugar |
| `POST /admin/eventos/{evento}/{accion}` | Abrir, pausar, reanudar, agotar; red privada y bitácora |

### Inscripción del ejemplo

Una transacción toma el lugar solo si queda cupo e inserta la inscripción:

```sql
UPDATE actividades SET ocupados = ocupados + 1
 WHERE id = $1 AND ocupados < cupo;   -- 0 filas: sin cupo
INSERT INTO inscripciones (actividad_id, persona_id) VALUES ($1, $2);
-- UNIQUE (actividad_id, persona_id): si falla, ROLLBACK devuelve el lugar
```

No hay reserva temporal: el lugar se toma al confirmar. La fila da derecho a entrar, no garantiza cupo, y la página debe decirlo.

## 4. Tecnología y versiones

Ni Go ni Docker publican versiones LTS. Go mantiene las dos últimas versiones mayores; de Docker Engine se usa la rama vigente. Versiones consultadas el 28/12/2026:

| Componente | Versión | Nota |
|---|---|---|
| Go | 1.27.5 | Última estable. La anterior con soporte es 1.26.12 |
| Docker Desktop | 4.103.0 | La rama vigente de Docker Engine es la 29 |
| PostgreSQL | 18.7 | Soporte hasta 11/2030. La 19.0 salió hace un mes |
| Redis | 8.2.13 | Rama con soporte hasta 9/2030; la más nueva es 8.12. El PDF usó Redis 7: los scripts se vuelven a probar |

| Necesidad en Go | Propuesta |
|---|---|
| HTTP | `net/http`, sin framework |
| Redis | `go-redis/v9`, scripts Lua con `embed` |
| PostgreSQL | `pgx/v5`, SQL escrito a mano |
| Pase ES256 | `golang-jwt/v5` |
| Logs y métricas | `log/slog`, cliente de Prometheus |
| Tests de integración | `testcontainers-go` |

El turno se firma con una clave local (HMAC), porque solo lo verifica la fila. El pase usa ES256: el sistema protegido puede verificarlo, pero no emitirlo.

## 5. Correcciones a la especificación

| # | Problema | Propuesta |
|---|---|---|
| 1 | **El reingreso no funciona.** `join.lua` es idempotente y devuelve siempre el índice vencido. | `rejoin.lua`, que asigna un índice nuevo solo si el anterior venció. |
| 2 | **Contradicción si cae Redis.** §8 exige consultar `activos` en cada operación; §10 dice que los pases siguen sirviendo. | Si Redis no responde, se acepta el pase con firma vigente y se registra. Si responde que no está activo, se rechaza. |
| 3 | **El latido extiende la sesión pero no el pase**, que vence igual a los 10 min. | El latido reemite el pase, hasta un tope absoluto. |
| 4 | **El latido no puede aplicar el tope.** `activos` guarda el vencimiento, no el inicio. | Guardar también el inicio de cada sesión. |
| 5 | **El regulador no valida su token de barrera** y el objetivo se perdería al cambiar de líder. | Pasar la época del líder a `tick.lua`. Guardar `objetivo` y `version` en Redis. |
| 6 | **La hora viene de cada instancia**, aunque §10 recomienda la de Redis. | Usar `TIME` en los scripts, con reloj inyectable solo en tests. |
| 7 | **El objetivo dinámico sobrecorrige** (§7): casi 4 min sin admitir a nadie. | No reducirlo mientras esté por debajo de las sesiones activas. |
| 8 | **La caché puede romper la frescura.** `stale-while-revalidate=30` admite datos de unos 32 s; el objetivo es < 5 s. | Reducirlo a 2 s y usar `stale-if-error=30`, si hay CDN y lo admite. |

## 6. Etapas

| Etapa | Contenido | Se da por terminada cuando |
|---|---|---|
| **0. Base** | Módulo Go, compose con Redis y PostgreSQL, CI con lint, tests y `-race` | Un clon limpio levanta y pasa CI |
| **1. Núcleo de la fila** | Scripts Lua corregidos, fases, turno y pase firmados, API, regulador con objetivo fijo | Las invariantes 2, 3 y 4 resisten tests concurrentes contra Redis real, y se rechazan pases alterados o vencidos |
| **2. Recorrido completo** | Proxy, página de espera, inscripciones de ejemplo | Una persona entra, espera, canjea y se inscribe; sin pase se rechaza; con miles de intentos concurrentes no se supera ningún cupo |
| **3. Control y fallas** | Objetivo dinámico, liderazgo con arriendo, réplica de Redis, métricas y alertas | Sobrevive a la caída del regulador y de Redis con las inscripciones abiertas |
| **4. Plantilla lista** | Configuración por evento, guía de integración, prueba de carga, guía de operación | Otro sistema se integra siguiendo solo la guía, y se cumple la carga acordada |

**Primer hito: etapas 0 a 2.**

## 7. Pendiente de definir

| Tema | Se asume por ahora | Bloquea |
|---|---|---|
| Personas esperadas al abrir y sesiones que soporta el sistema | Valores configurables; el caso del PDF (100.000 y 2.000) como techo de diseño | Prueba de carga, etapa 4 |
| ¿Se exige cuenta o número de socio para tomar turno? | Opcional por configuración | Etapa 1 |
| Anticipación con que abre la fila | 30 min, configurable | No bloquea |
| ¿Una fila por apertura o una por actividad? | Una por apertura; varias actividades comparten la fila | Etapa 1 |

## 8. Riesgos

- **El sistema protegido es el límite real.** El objetivo inicial sale de medir su saturación y tomar cerca del 70 % (§12).
- **Automatización.** Sin sorteo, un programa rápido tiene ventaja. El control más efectivo es un turno por cuenta verificada.
- **Redis puede perder escrituras al conmutar.** `WAIT 1` reduce el riesgo, no lo elimina. Por eso la invariante 1 depende solo de PostgreSQL.

## 9. Ambiente de desarrollo

Docker Desktop en Windows necesita la virtualización activada en la BIOS y WSL 2.
