# Sistema distribuido de tres capas: alta disponibilidad y resiliencia

**Tarea #995 · Sistemas Distribuidos · Universidad del Caribe**
**Integrantes:** Carlos Daniel Que Pérez, Gael Alberto Navarrete Pacheco
**Repositorio base:** [tuxtter/distributedsystems](https://github.com/tuxtter/distributedsystems)

## 1. Resumen

Se desplegó con Docker Compose una tienda de ejemplo con arquitectura de tres capas (presentación, aplicación y datos), con balanceo de carga, IP virtual compartida (Keepalived) y bases de datos replicadas. Sobre el repositorio base se mejoraron los puntos señalados en `ToDo.md` (MongoDB 2.1, Redis 2.2 y 2.3, Galera punto 3) y se ejecutaron las pruebas de `TEST-PLAN.md`.

Objetivos: **resiliencia, alta disponibilidad y escalabilidad.**

## 2. Arquitectura

```mermaid
flowchart TD
  U[Navegador o cliente] --> E[presentation-entry<br/>HAProxy puerto 80]
  E --> V1{{IP virtual 172.30.0.250}}
  V1 --> L1[presentation-lb master y backup<br/>HAProxy + Keepalived]
  L1 --> W[web1 · web2 · web3<br/>Nginx]
  W --> V2{{IP virtual 172.31.0.250}}
  V2 --> L2[application-lb master y backup<br/>HAProxy + Keepalived]
  L2 --> A[app1 · app2 · app3<br/>API Node.js :8080]
  A --> R[(Redis + réplica<br/>3 Sentinels)]
  A --> M[(MongoDB rs0<br/>3 nodos)]
  A --> D[db-lb<br/>HAProxy TCP]
  D --> G[(Galera<br/>galera1 · galera2 · galera3)]
```

| Capa | Componentes | Función |
|---|---|---|
| Entrada | `presentation-entry` (HAProxy) | Única puerta hacia el navegador (puerto 80); envía a la IP virtual de presentación |
| Presentación | 2 HAProxy + 2 Keepalived (`172.30.0.250`), 3 nodos Nginx | Reparto por turnos (round robin) entre `web1-3` |
| Aplicación | 2 HAProxy + 2 Keepalived (`172.31.0.250`), 3 nodos API Node.js | Reparto por turnos entre `app1-3` |
| Datos | `db-lb` + 3 nodos MariaDB Galera | Catálogo de productos (SQL) |
| Datos | MongoDB, replica set `rs0` de 3 nodos | Reseñas de productos |
| Datos | Redis principal + réplica + 3 Sentinels | Caché del catálogo (60 s) |
| Monitoreo | Nagios (puerto 8088) | Disponibilidad de puertos y HTTP |

**Redes:** `edge` (172.30.0.0/24), `application` (172.31.0.0/24, interna) y `database` (interna). Solo el puerto 80 (tienda) y el 8088 (Nagios) se publican en el equipo.

**Endpoints de la API:** `GET /products/cheapest`, `GET|POST /products/{sku}/reviews`, `POST /cache/clear`, `GET /health`. La respuesta incluye el encabezado `x-request-trace` con el recorrido de la petición.

## 3. Cambios respecto al repositorio base

| # | Cambio | Archivos |
|---|---|---|
| 1 | **Galera detrás de un HAProxy** (`db-lb`): puerto 3306 para escritura (un solo nodo activo, `galera1`; `galera2` y `galera3` de respaldo) y 3307 para lectura (reparto entre los 3). La API usa `DB_HOST=db-lb` en lugar de `galera1` | `haproxy/db.cfg`, `docker-compose.yml` |
| 2 | **MongoDB como replica set** `rs0` de 3 nodos (`mongodb` con prioridad 2), con keyfile compartido en la imagen y un servicio de una sola vez (`mongo-init`) que inicializa el conjunto. La API se conecta con `replicaSet=rs0` | `mongo/`, `application/index.js`, `application/init-db.js` |
| 3 | **Redis con réplica y 3 Sentinels**; la API usa el cliente de Sentinel. **Decisión (2.3): Redis es una caché desechable**, sin persistencia (`--save "" --appendonly no`); si se pierde, la API recarga desde Galera | `redis/sentinel.conf`, `application/index.js` |
| 4 | **Ajuste de los 4 HAProxy**: `timeout connect 1s`, `timeout check 1s`, `retries 2`, `option redispatch 1`, y `default-server inter 1s fall 2 rise 2 on-marked-down shutdown-sessions` | `haproxy/presentation-*.cfg`, `haproxy/application-*.cfg` |
| 5 | **Arranque controlado de Galera**: variables `GALERA1_BOOTSTRAP` y `GALERA1_FORCE_BOOTSTRAP` (en `.env`) para que `galera1` pueda unirse a un clúster vivo o fundarlo | `docker-compose.yml`, `.env` |
| 6 | Los Sentinels montan la carpeta `redis/` (y no el archivo suelto) | `docker-compose.yml` |
| 7 | **Scripts de operación**: `levantar.sh`, `encender.sh`, `apagar.sh` y el panel `estado.py` | raíz del repositorio |

## 4. Despliegue

Requisitos: Docker Desktop (o Docker Engine) con Compose, y unos 6 a 8 GB de RAM libres para Docker (~30 contenedores).

```bash
git clone https://github.com/CarlosDanielQuePerez/Distributed-three-tier-store-demo.git
cd Distributed-three-tier-store-demo
cp .env.example .env      # contraseñas de ejemplo: solo para laboratorio local
./levantar.sh             # primera vez: construye, levanta y verifica
```

- **Tienda:** `http://localhost/` · **Nagios:** `http://localhost:8088/nagios/` (usuario `nagiosadmin`)
- **Panel de estado (opcional):** `python3 estado.py` y abrir `http://localhost:8090`
- **Apagar de forma segura:** `bash apagar.sh` (apaga primero `galera3` y `galera2`, para que `galera1` quede de último)
- **Volver a encender:** `bash encender.sh` (detecta si Galera quedó apagada por completo y la recupera)

> Las contraseñas de `.env.example` son de ejemplo. El `.env` no se sube al repositorio.

## 5. Pruebas realizadas

Entorno: un solo equipo con WSL2 (unos 3.7 GB de RAM para Docker). Las pruebas de carga usan `ab` (Apache Bench). Los resultados originales están en la carpeta `pruebas/`.

### 5.1 Verificación base (TEST-PLAN punto 1)

Con el sistema recién levantado se comprobó: tienda con HTTP 200; `wsrep_cluster_size = 3`; cada IP virtual en su Keepalived master; el recorrido `x-request-trace` rota entre `webnode1-3` y `app1-3`; la primera petición da `cache miss` (consulta a Galera) y las siguientes `cache hit` (Redis).

### 5.2 Galera: un nodo caído, sin y con `db-lb` (punto 3)

Prueba: `ab -t 40 -c 20` sobre `/api/products/cheapest`, vaciando el caché cada segundo para forzar consultas a la base de datos, y apagando `galera1` a los 10 s.

| | Peticiones completadas | Respuestas con error | Req/s | Clúster tras reiniciar `galera1` |
|---|---|---|---|---|
| **Antes** (API con `DB_HOST=galera1`) | 25,392 | **10,544 (~41%)** | 556 | 3 nodos |
| **Después** (API con `db-lb`) | 20,148 | **20 (~0.1%)** | 499 | 3 nodos |

Las 20 respuestas con error probablemente corresponden a peticiones en curso en el instante del corte, pero esto no se comprobó.

### 5.3 MongoDB: primario caído (punto 3)

Prueba: `ab -t 40 -c 20` sobre `/api/products/ST-001/reviews`, apagando `mongodb` (el primario) a los 10 s.

Resultado: 18,726 peticiones, **0 errores**, 459 req/s. `mongodb2` fue elegido primario y, al reiniciar, `mongodb` recuperó el cargo (prioridad 2).
*Matices:* `docker stop` es un apagado ordenado, que facilita la elección, y solo se probaron lecturas.

### 5.4 Redis: principal caído (punto 3): failover NO logrado

Prueba: `ab -t 40 -c 20`, apagando `redis` a los 10 s. Resultado: 9,085 peticiones, 1 error, 189 req/s. **Sentinel no promovió a `redis2`**: treinta segundos después seguía indicando a `redis` como principal, y al reiniciar volvió como principal.

Causa observada: los tres Sentinels estaban casi todo el tiempo en **modo TILT** (57 eventos `+tilt` en 10 minutos). En ese modo Sentinel no declara caído a ningún nodo. Se midieron saltos del reloj del entorno WSL2: el reloj de pared avanzaba +1.1 a +1.3 s y luego +2.2 s cada ~33 s, mientras el reloj monotónico avanzaba normal (+0.10 s). No se logró corregir el reloj (`hwclock` no existe en el entorno). La configuración de Sentinel (quórum 2, réplica y otros Sentinels conocidos) estaba correcta. **No se verificó el failover en otro entorno.**

### 5.5 Balanceadores y nodos caídos (punto 3)

Prueba: `ab -t 30 -c 20`, apagando el componente a los 8 s (`docker compose stop`).

| Componente apagado | Completadas | Errores (Non-2xx) | Req/s | p99 | Más lenta |
|---|---|---|---|---|---|
| `presentation-lb-master` | 18,570 | 0 (3 conexiones fallidas) | 619 | 81 ms | 5.0 s |
| `application-lb-master` | 5,098 | 0 | 149 | 1,036 ms | 12.2 s |
| `web1` | 6,518 | 12 (~0.18%) | 217 | 51 ms | 24.4 s |
| `app1` | 14,297 | 22 (~0.15%) | 477 | 58 ms | 19.3 s |

En los cuatro casos el servicio se mantuvo y, tras restaurar, cada IP virtual volvió a su master. Casi no hubo errores, pero algunas peticiones esperaron hasta 24 s.

### 5.6 Tiempo de failover de la IP virtual (punto 3)

Se apagó el HAProxy master con un cliente que pedía cada 50 ms, y se vigiló cuándo aparecía la IP en el backup (precisión ~0.5 s; el apagado incluye ~1 s de `docker stop`).

| Capa | IP en el backup a los | Cliente |
|---|---|---|
| Presentación (`172.30.0.250`) | **5.1 s** | 0 errores; una petición esperó 5.0 s |
| Aplicación (`172.31.0.250`) | **4.1 s** | 7 respuestas 502 en ~0.5 s y una petición de 4.1 s |

El plan de pruebas espera unos 3 a 4 s: aplicación cumple y presentación queda un poco por encima. Tras restaurar, la IP regresó al master.

### 5.7 Ajuste de los HAProxy: antes y después (punto 3)

Prueba: matar `web1` o `app1` (`docker compose kill`) con un cliente que pide cada 100 ms.

| | Antes del ajuste | Después del ajuste |
|---|---|---|
| `kill web1` | una petición con **503 tras 20.0 s** | espera total de **2.6 s**: dos peticiones de ~1 s que terminaron bien y una fallida rápida (`000`, 0.6 s) |
| `kill app1` | una petición con **503 tras 20.0 s** | espera total de **2.9 s**: dos de ~1 s correctas y una con `502` (0.9 s) |

Hipótesis (no comprobada): los 20 s eran 4 intentos de 5 s (`timeout connect` y reintentos sin cambiar de nodo). Es una sola muestra por caso, con un solo cliente.

### 5.8 Caos (punto 4)

Script casero (no se usó Netflix Chaos Monkey): 6 rondas que matan con `docker compose kill` un contenedor al azar, con una sonda cada 100 ms y el caché vaciándose cada segundo. Víctimas sorteadas: `web3`, `web1`, `application-lb-backup`, `redis2` (dos veces) y `app1`.

| Hipótesis | Resultado |
|---|---|
| Disponibilidad ≥ 99% y p95 < 0.5 s | 1,876 de 1,880 respuestas 200 (**99.79%**), p95 de 0.007 s: **se cumple por conteo de peticiones** |

Lectura crítica: los 4 fallos (3 sin respuesta y un 502) coincidieron con las muertes de `web3`, `web1` y `app1`, y el cliente quedó bloqueado entre ~17 y ~19 s en cada una (con la configuración previa al ajuste de 5.7). Medida en tiempo y no en peticiones, la disponibilidad fue menor. Las víctimas sorteadas fueron en su mayoría de bajo impacto.

### 5.9 Recuperación tras un apagado no limpio (punto 4)

Tras apagar el entorno sin el orden correcto, el stack no se reformó solo:

- Los 3 nodos de Galera quedaron con `seqno: -1` y `safe_to_bootstrap: 0`. Se recuperó **forzando el arranque de `galera1`** (`MARIADB_GALERA_FORCE_SAFETOBOOTSTRAP`), válido aquí porque los datos son solo el catálogo de ejemplo y las pruebas no escribieron en Galera. En un sistema real habría que comparar la posición de cada nodo antes de elegir cuál funda el clúster.
- Los Keepalived master quedaron en bucle (`daemon is already running`) tras un `restart`; se resolvió **recreándolos** (`up -d --force-recreate`).
- Nagios quedó "Up", pero Apache no arrancó (`httpd already running`); se resolvió recreando el contenedor.
- Los Sentinels fallaron al montar `sentinel.conf`; se resolvió montando la carpeta `redis/`.
- Una variable exportada en la terminal (`source .env`) pesaba más que el archivo `.env` y `galera1` siguió en modo "fundar" hasta ejecutar `unset` y recrearlo.

### 5.10 Observabilidad: Nagios (punto 5)

Nagios vigilaba 15 servicios (HTTP de `web1-3`, `app1-3` y los 4 HAProxy; TCP de `galera1-3`, `mongodb` y `redis`), todos en OK. **No vigila** `db-lb`, `mongodb2/3`, `redis2`, los Sentinels, `presentation-entry`, los Keepalived ni las IP virtuales, ni el estado interno de los clústeres.

Por las plantillas, los servicios se revisan cada 10 min, reintentan cada 2 min y alertan tras 3 intentos fallidos; es decir, una alerta firme tardaría de 4 a 14 min (**calculado, no medido**). Se intentó agregar los componentes faltantes con revisiones cada minuto, pero la validación de la configuración falló y **no se aplicó**; Nagios sigue con su configuración original.

## 6. Cobertura del plan de pruebas

| Punto | Estado |
|---|---|
| 1. Base y funcional | Hecho (5.1) |
| 2. Rendimiento (humo, carga, estrés, pico, resistencia, efecto del caché) | **Pendiente sobre el sistema final** [COMPLETAR: resultados de `ab`] |
| 3. Alta disponibilidad y failover | Hecho, con Redis sin failover (5.2 a 5.7) |
| 4. Caos | Parcial: fallas de contenedores y recuperación total (5.8, 5.9); sin fallas de red, recursos o dependencia lenta |
| 5. Observabilidad | Parcial: configuración revisada, sin medir el tiempo de detección (5.10) |

## 7. Limitaciones y trabajo futuro

- `presentation-entry` y `db-lb` son **puntos únicos de falla** (limitación aceptada en el plan).
- `db-lb` comprueba solo que el puerto 3306 responda, no que el nodo esté sincronizado; las escrituras van a un único nodo por diseño.
- Galera **no se reforma sola** si se apagan los tres nodos a la vez (ver 5.9); por eso `apagar.sh` apaga `galera1` de último.
- El failover de Redis no pudo demostrarse en este entorno (5.4).
- La etiqueta `galera1` del encabezado `x-request-trace` está fija en el código de la API y no indica el nodo real que respondió.
- Todo corre en un solo equipo, por lo que los resultados reflejan sus recursos, no el diseño.
- Pendiente: pruebas de rendimiento del sistema final, vigilancia de Nagios ampliada, y repetir el failover de Redis en un entorno con reloj estable.

## 8. Contenido del repositorio

`docker-compose.yml` · `.env.example` · `haproxy/` · `keepalived/` · `application/` · `web/` · `database/` · `mongo/` · `redis/` · `nagios/` · `pruebas/` (resultados originales) · `levantar.sh` · `encender.sh` · `apagar.sh` · `estado.py`

> `pruebas/failover-intento1` conserva una corrida anterior en la que el `restart` de Keepalived causó el bucle descrito en 5.9.
