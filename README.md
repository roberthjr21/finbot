# 💰 FinBot

Asistente financiero multiusuario sobre WhatsApp, con API autenticada y panel web en Next.js.

`Node.js ≥ 22.5` · `Baileys` · `SQLite` · `Next.js` · `Gemini / Claude`

## Arquitectura

```mermaid
flowchart LR
  U[Usuario] <--> B[bot.js · Baileys]
  B --> C[comandos.js · sin IA]
  B --> I[ia.js · Gemini / Claude]
  C --> D[(SQLite)]
  I --> A[acciones.js] --> D
  W[web/ · Next.js] -->|HTTP + token, desde el servidor| P[api.js] --> D
  S[programador.js · cada minuto] --> D
  S --> B
```

| Módulo | Responsabilidad |
|---|---|
| `bot/finanzas.js` | Fuente única de cálculo para bot, análisis y API |
| `bot/migraciones.js` | Migraciones versionadas (tabla `schema_migraciones`) |
| `bot/programador.js` | Recordatorios, recurrentes y alertas |
| `bot/db-admin.js` | Respaldo y restauración verificados |
| `web/` | Panel; nunca accede directo a SQLite ni a WhatsApp |

## Decisiones de diseño

- **Ejecución única de recurrentes:** cada fecha se registra con una clave única, aun tras reinicios.
- **Migraciones aditivas:** si hay datos, se crea una copia verificada antes; si la copia falla, no se migra.
- **Límites persistentes:** códigos, verificaciones y escrituras se cuentan en SQLite dentro de transacciones.
- **Entrega:** cola *outbox* en SQLite con reintentos, y orden FIFO de respuestas por cuenta.
- **Confirmación humana:** lo extraído de audios y recibos solo se guarda si respondes `sí`.
- **Alertas deterministas:** se calculan con código, no con IA.

## Modelo de seguridad

| Control | Implementación |
|---|---|
| Autenticación web | OTP de 6 dígitos por WhatsApp: 5 min, un solo uso, máx. 5 intentos |
| Sesión | Cookie protegida de 7 días, revocable; `Secure` en producción |
| API | `API_TOKEN` usado solo desde el servidor de Next.js |
| Registro | Cerrado por defecto (`NUMEROS_PERMITIDOS`) |
| Aislamiento | Cada usuario accede solo a sus datos |
| Secretos en producción | `API_TOKEN` y `SECRETO_SESION` distintos, de 32+ caracteres |

## Qué puedes hacer

| Quiero…                  | Escribe, por ejemplo                      |
|--------------------------|-------------------------------------------|
| Anotar un gasto          | `/gasto 20000 comida almuerzo`            |
| Anotar un ingreso        | `/ingreso 1500000 salario quincena`       |
| Saber cuánta plata tengo | `/saldo`                                  |
| Ver un resumen           | `/resumen mes`                            |
| Poner un presupuesto     | `/presupuesto comida 300000`              |
| Anotar lo que debo       | `/debo 50000 Juan`                        |
| Anotar lo que presté     | `/presto 50000 Pedro`                     |
| Crear un recordatorio    | `/recordar mañana pagar arriendo 800000`  |
| Ahorrar para una meta    | `/meta Viaje 3000000 200000 mensual`      |
| Deshacer lo último       | `/deshacer`                               |
| Ver la guía              | `/guia`                                   |

Los comandos con `/` funcionan **sin inteligencia artificial**. Para escribir en lenguaje normal, enviar notas de voz o fotos de recibos, necesitas una clave de IA.

## Instalación

### Necesitas
- Node.js 22.5 o superior, `npm` y `pnpm`.
- Un número de WhatsApp para el bot (mejor uno secundario: la librería no es oficial y WhatsApp podría bloquearlo).
- Opcional: una clave de Gemini o Anthropic. Las notas de voz y las fotos usan Gemini.

### 1. Descarga el proyecto

```bash
git clone https://github.com/roberthjr21/finbot.git
cd finbot
```

### 2. Arranca el bot

```bash
cd bot
npm ci
cp .env.example .env
```

Abre `bot/.env` y completa:

| Variable | Qué poner |
|---|---|
| `NUMEROS_PERMITIDOS` | Tu número con indicativo, sin `+` ni espacios: `573001234567` |
| `API_TOKEN` | Una clave larga, aleatoria y secreta |
| `GEMINI_API_KEY` o `ANTHROPIC_API_KEY` | Tu clave de IA (opcional) |

```bash
npm start
```

La primera vez, escanea el QR desde el WhatsApp del bot (**Dispositivos vinculados**).

### 3. Arranca la web

En **otra terminal**, desde la carpeta `finbot`:

```bash
cd web
pnpm install --frozen-lockfile
cp .env.example .env.local
```

En `web/.env.local`:

```dotenv
BOT_API_URL=http://127.0.0.1:3001
BOT_API_TOKEN=el_mismo_valor_de_API_TOKEN
```

```bash
pnpm dev
```

Abre <http://localhost:3000>.

## Cómo entrar a la web

1. Escríbele primero al bot por WhatsApp.
2. En la web, pon tu número con indicativo (`573001234567`).
3. El bot te envía un código de 6 dígitos.
4. Escríbelo en la web. El código vence en 5 minutos y la sesión dura 7 días.

## Pruebas

```bash
cd bot && npm ci && npm test && npm audit
cd ../web
pnpm install --frozen-lockfile
pnpm test && pnpm typecheck && pnpm lint && pnpm build
pnpm test:integration
pnpm exec playwright install chromium && pnpm test:e2e
```

Usan bases temporales y no requieren vincular WhatsApp ni credenciales reales.

## Antes de publicar o desplegar

- No subas `.env`, `.env.local`, `bot/auth/` ni archivos `*.db`.
- En producción, define `NODE_ENV=production` y `WEB_ORIGEN=https://tu-dominio`, y ejecuta bot y panel como servicios separados.
- No expongas la API del bot directamente a internet.

## Más documentación

- [Bot: comandos y configuración](bot/README.md)
- [Panel web y despliegue](web/README.md)
- [Operación, respaldos y recuperación](docs/OPERACION_Y_RECUPERACION.md)
- [Privacidad y retención de datos](docs/PRIVACIDAD_Y_RETENCION.md)
- [Auditoría](docs/AUDITORIA.md)
