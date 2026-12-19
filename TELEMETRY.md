# Brain usage metrics: the contract

Brain, Aprende's desktop app, sends **pseudonymous usage metrics**: which product outcomes happen
and how often, such as opening a Mind or creating a project. This document says exactly what is
sent, what never is, how the identifiers work, where the data goes, how long it is kept and how to
turn it off. It describes the code as it is; when the code changes, this document changes with it.

The source of this document lives in Brain's repository (`docs/telemetry-contract.md`) and is
published here automatically on every change.

## What is measured

Only the events of a closed catalog compiled into the app. Each property takes one of a fixed list
of values: there is no free text, no number and no path. An event or a value outside the catalog
is rejected before it is queued.

| Event | Category | Properties and their only values |
|---|---|---|
| `AppFirstLaunched` | lifecycle | — |
| `AppLaunched` | lifecycle | — |
| `MindCreated` | mind | `mind.origin`: `onboarding`, `addDialog`, `emptySpace`, `repair` |
| `MindCloned` | mind | `mind.entry`: `onboarding`, `addDialog`; `clone.content`: `mind`, `empty` |
| `MindCloneFailed` | mind | `mind.entry`: `onboarding`, `addDialog`; `failure.reason`: `notAMind`, `auth`, `network`, `unknown` |
| `MindConnected` | mind | `connection.entry`: `settings`, `changes`, `afterCreate`, `emptySpace`, `agent`; `connection.registry`: `saved`, `pending` |
| `MindConnectionFailed` | mind | `connection.entry` (as above); `failure.reason`: `remoteNotEmpty`, `alreadyConnected`, `auth`, `network`, `pushFailed`, `unknown` |
| `MindOpened` | mind | `mind.entry`: `user`, `restore`, `startup` |
| `ProjectCreated` | content | `project.actor`: `person`, `brain` |
| `DocumentWritten` | content | `document.actor`: `person`, `brain`; `document.change`: `created`, `revised` |
| `PieceCreated` | content | `piece.kind`: `canvas`, `deck`, `email`, `page`, `artifact`, `edit`; `piece.actor`: `person`, `brain` |
| `BrainTurnFinished` | ai | `brainTurn.provider`: `claudeCode`, `codexAppServer`, `acp`; `brainTurn.result`: `completed`, `stopped`, `failed` |
| `TeammateCreated` | team | `teammate.source`: `template`, `scratch`; `teammate.provider`: `claudeCode`, `codexAppServer`, `acp` |
| `RoomStarted` | team | — |
| `ContextChatMessageSent` | team | `contextChat.place`: `entity`, `list`, `today`, `mind`; `contextChat.area`: `projects`, `experiments`, `research`, `productions` (an entity's area), `list`, `mind`, `today`; `contextChat.kind`: `brain`, `room` |
| `ConsensusStarted` | team | — |
| `SkillActivated` | ai | — |
| `AutomationCreated` | ai | `automation.source`: `brainProposal`, `template` |
| `MediaGenerated` | ai | `media.kind`: `image`, `video`, `audio`; `media.operation`: `generate`, `edit`, `variations`, `speech`, `sfx`, `music` |

Every event also carries this context, and nothing else:

- `outcomeCategory`: the category of the table above;
- `appVersion`, `releaseChannel` (`prod` or `dev`), `platform` (`macos`, `windows`, `linux`,
  `other`), `arch` (`arm64`, `x64`, `other`) and `schemaVersion` (`1`);
- `mindId`, only when the event concerns a Mind that keeps versions (see below);
- `$insert_id`, a deterministic identifier that lets PostHog drop a duplicate of the same fact;
- `$process_person_profile: false`, so PostHog builds no person profile;
- `$geoip_disable: true`, so PostHog does not look up a location;
- the time the fact happened.

The event's `distinct_id` is the device identifier (below). There is no autocapture, no click
tracking, no session recording and no heatmap.

Settings → Privacy shows this same catalog, read from the running app, so the list on screen cannot
drift from what leaves the device.

## What is never measured

- The content of documents, projects, conversations, prompts or generated media.
- Names or paths of files, folders, projects or Minds; repository addresses; git output.
- Your name, email, account or any other account data.
- An IP address set by the app: the app never sets `$ip` (see below).
- Counts, durations or sizes: v1 has no numeric property.
- Anything about what you click or look at: only outcomes are reported.

## The identifiers and what they link

- **`device_id`**: a random UUID v4 created on first use and kept in the app's data folder
  (`{app data}/telemetry/device.json`), never inside a Mind. It is the event's `distinct_id`, so it
  **links all the events of one installation**. Settings → Privacy → «Reset identifier» replaces it
  with a new random one; turning the metrics off keeps it.
- **`mindId`**: derived, not random. It is the first 32 hexadecimal characters of
  HMAC-SHA256(`TELEMETRY_MIND_KEY_V1`, root commit), where the root commit is the first commit of
  the Mind's history. It is computed in memory when a Mind is opened and is absent when the Mind
  has no history yet. Because every copy of a Mind shares its root commit, `mindId` **links the
  devices that open the same Mind**. It is derived from nothing else: not the Mind's folder, name
  or address.
- **Pseudonymous, not anonymous.** The HMAC key is the same in every build and is inside the
  binary. Someone who knows a Mind's history (its root commit) and extracts the key from the app
  could compute that Mind's `mindId` and recognize its events.

## The IP address

Sending an event is an HTTPS request, so PostHog necessarily sees the IP address of the connection
in order to receive it and answer. Brain does not add it to any event (`$ip` is never set), marks
every event with `$geoip_disable: true`, and both PostHog projects have GeoIP enrichment off and
«Discard client IP data» on, so the address is **not stored** with the events and **no location is
derived** from it.

## Where the data goes and how long it stays

- **PostHog Cloud, US region** (`https://us.i.posthog.com`). Release builds report to Aprende's
  «Brain Prod» project; development builds to a separate «Brain Dev» project.
- **Retention: 1 year.** Events older than that are deleted.
- On the device, events wait in a bounded queue in the app's data folder (at most 1,000 events and
  1 MiB; the oldest are dropped first). They are sent in batches every 60 seconds or every 50
  events; an event that could not be sent within 7 days is discarded.
- Until you answer the first-use notice, events are kept in memory only, never on disk. «Got it»
  queues them; «Turn off» discards them.

## How to turn it off

Any one of these turns the metrics off:

1. **The switch** in Settings → Privacy (or «Turn off» on the first-use notice). Turning it off
   stops new requests, aborts one in progress and deletes the queue before the switch confirms.
   What was already transmitted cannot be recalled.
2. **The environment variable `BRAIN_TELEMETRY=off`** for the app's process.
3. **An organization (system) policy**: the file
   `/Library/Application Support/Brain/policy.json` on macOS or
   `%ProgramData%\Brain\policy.json` on Windows with `{"telemetry": false}`. A policy file that
   cannot be read or parsed is also treated as off. Settings → Privacy then shows «Turned off by
   your organization's policy» and the switch is locked.
4. **A build without metrics**: building Brain with `BRAIN_TELEMETRY_BUILD=off` compiles no
   PostHog key into the app, which can then never send anything. (Development builds also send
   nothing unless `BRAIN_TELEMETRY=dev` is set.)

## How this is enforced

- The catalog and its validation live in the app's `brain-telemetry` library; one component owns
  the queue and the sending, and the window and the agents can only report catalog events through
  it.
- Release builds are checked in CI: the built executable must carry the expected PostHog host and
  exactly the expected project key, and no personal PostHog key.

---

## Resumen en español

Brain envía **métricas de uso seudónimas**: qué resultados ocurren en la app (abrir un Mind, crear
un proyecto, generar una imagen…) y con qué frecuencia. Solo los eventos de la tabla de arriba, con
propiedades de valores fijos.

- **Nunca** se envía contenido, nombres o rutas de archivos, carpetas, proyectos o Minds, datos de
  tu cuenta ni cantidades.
- **Identificadores:** `device_id` es aleatorio por instalación y vincula los eventos de ese
  dispositivo (se puede restablecer en Ajustes → Privacidad). `mindId` se deriva con HMAC del
  primer commit del Mind y vincula los dispositivos que abren el mismo Mind. Es seudónimo, no
  anónimo: quien conozca la historia de un Mind y extraiga la clave del binario podría reconocerlo.
- **IP:** PostHog la ve para recibir la petición; Brain no la agrega a ningún evento, desactiva
  GeoIP y los proyectos descartan la IP, así que no se guarda.
- **Destino y retención:** PostHog Cloud, región de EE. UU.; los datos se conservan 1 año.
- **Cómo se apaga:** el interruptor de Ajustes → Privacidad (o «Desactivar» en el aviso),
  `BRAIN_TELEMETRY=off`, la política de la organización (`policy.json` con
  `{"telemetry": false}`) o compilar con `BRAIN_TELEMETRY_BUILD=off`.
