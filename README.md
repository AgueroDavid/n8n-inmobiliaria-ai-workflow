# Gestión y Enrutamiento Automático de Consultas Inmobiliarias (n8n + Gemini)

Automatización construida en **n8n** para resolver un caso de uso real del sector inmobiliario: la recepción mediante formulario web, clasificación inteligente con IA (**Google Gemini 3.1 Flash-Lite**), registro estructurado en **Google Sheets** y enrutamiento automático de notificaciones por **Telegram** o **Gmail** según la urgencia del caso.

---

## Problema operativo que resuelve

En la operación diaria de una inmobiliaria, las consultas e incidencias llegan sin priorización ni clasificación previa (averías críticas, reclamos de mantenimiento, dudas de expensas, solicitudes comerciales). Cuando el triage es manual:

- **Se pierden minutos críticos en emergencias reales** (pérdidas de gas, inundaciones, cortes eléctricos) mezcladas entre consultas rutinarias.
- **Se generan demoras y reenvíos internos** hasta derivar cada caso al área correcta (*Comercial*, *Mantenimiento* o *Administración*).
- **Falta trazabilidad centralizada** para auditar tiempos de respuesta, volumen por departamento o incidencias repetidas por propiedad.
- **Los clientes no reciben confirmación inmediata**, lo que multiplica los reclamos por canales paralelos.

Este flujo estandariza la captura, clasifica cada mensaje con salida JSON estricta en segundos, guarda el registro en Google Sheets y dispara alertas diferenciadas según la criticidad.

---

## Arquitectura del flujo

```mermaid
flowchart LR
    A["1. Formulario Web<br/>(Form Trigger)"] --> B["2. Clasificador IA<br/>(Basic LLM Chain)"]
    G["Google Gemini 3.1 Flash-Lite"] -.-> B
    P["Structured Output Parser<br/>(JSON Schema)"] -.-> B
    B --> C["3. Google Sheets<br/>(Append Row)"]
    C --> D{"4. Switch<br/>(Urgencia)"}
    D -- "Salida 0: Alta" --> E["Telegram<br/>Alerta Prioritaria"]
    D -- "Salida 1: Media / Baja" --> F["Gmail<br/>Acuse de Recibo"]
```

### Etapa 1 — Captura (`n8n-nodes-base.formTrigger`)
Expone un formulario web público titulado **"Consultas e Incidencias - Inmobiliaria"** con 4 campos obligatorios:
- **Nombre** (`text`)
- **Email** (`email`)
- **Propiedad** (`text`, ej. `Depto 4B - Edificio Centro`)
- **Mensaje** (`textarea`)

### Etapa 2 — Clasificación con IA (`@n8n/n8n-nodes-langchain.chainLlm`)
Conecta el nodo **Basic LLM Chain** a dos subnodos:
- **Google Gemini Chat Model** (`@n8n/n8n-nodes-langchain.lmChatGoogleGemini`): utiliza `models/gemini-3.1-flash-lite` con `temperature: 0.2` para máxima consistencia en la clasificación.
- **Structured Output Parser** (`@n8n/n8n-nodes-langchain.outputParserStructured`): aplica un JSON Schema estricto (`additionalProperties: false`) que garantiza siempre estos 4 campos:
  - `departamento`: `"Comercial"` | `"Mantenimiento"` | `"Administración"`
  - `urgencia`: `"Alta"` | `"Media"` | `"Baja"`
  - `resumen`: resumen claro y concreto de 1 oración en español.
  - `respuesta_sugerida`: respuesta cordial y empática en español dirigida al cliente por su nombre.

### Etapa 3 — Registro en Google Sheets (`n8n-nodes-base.googleSheets`)
Agrega una nueva fila (*Append Row*) en la pestaña `Consultas_Inmobiliaria` con la fecha/hora formateada (`{{ $now.toFormat('dd/MM/yyyy HH:mm') }}`), los datos originales del formulario y los campos generados por la IA.

### Etapa 4 — Enrutamiento y Notificaciones (`n8n-nodes-base.switch`)
Evalúa el campo `urgencia` devuelto por Gemini y bifurca el flujo:
- **Salida 0 (`Alta`) → Telegram (`n8n-nodes-base.telegram`)**: envía una alerta prioritaria al chat o grupo de guardia con la propiedad, departamento asignado, urgencia, datos del cliente y resumen.
- **Salida 1 (`Media` o `Baja`) → Gmail (`n8n-nodes-base.gmail`)**: envía un correo automático de acuse de recibo al cliente utilizando `respuesta_sugerida` y el detalle del registro.

---

## Estructura del repositorio

```text
.
├── workflows/
│   └── gestion-consultas-inmobiliaria.json   # Workflow de n8n sanitizado y listo para importar
├── assets/
│   ├── google-sheets.png                     # Captura del registro estructurado en Google Sheets
│   ├── telegram-alerta.png                   # Captura de alerta prioritaria en Telegram
│   └── gmail-acuse.png                       # Captura de acuse de recibo automático en Gmail
├── compose.yaml                              # Docker Compose opcional para levantar n8n localmente
├── .gitignore                                # Exclusión de secretos, datos locales y temporales
└── README.md                                 # Documentación completa del proyecto
```

---

## Capturas y demostración

### Registro automático en Google Sheets
Cada consulta recibida se clasifica con Gemini y se registra en la hoja `Consultas_Inmobiliaria` con etiquetas desplegables de departamento, semáforo de urgencia y resumen generado por IA.

![Registro automático en Google Sheets](assets/google-sheets.png)

### Alerta prioritaria en Telegram (Urgencia Alta)
Cuando una incidencia se clasifica como **Alta**, el flujo deriva el caso por la salida prioritaria y notifica de inmediato al canal operativo en Telegram.

![Alerta prioritaria en Telegram](assets/telegram-alerta.png)

### Acuse de recibo automático en Gmail (Urgencia Media / Baja)
Para consultas de urgencia **Media** o **Baja**, el cliente recibe un correo personalizado con la respuesta redactada por Gemini y el detalle del registro.

![Acuse de recibo en Gmail](assets/gmail-acuse.png)

---

## Requisitos previos

### 1. Instancia de n8n
Podés importar el flujo en **n8n Cloud** o en una instancia **self-hosted** (por ejemplo, usando el archivo `compose.yaml` incluido con Docker Compose):

```bash
docker compose up -d
```

Abrí n8n en [http://localhost:5678](http://localhost:5678).

### 2. Google Gemini API Key
1. Generá una API Key en [Google AI Studio](https://aistudio.google.com/apikey).
2. En n8n, creá una credencial de tipo **Google Gemini (PaLM) Api** con esa clave.

### 3. Planilla de Google Sheets
Creá una planilla en Google Sheets con una pestaña llamada exactamente:

```text
Consultas_Inmobiliaria
```

En la **fila 1** (empezando estrictamente en `A1`, sin filas de título arriba), colocá estos 9 encabezados exactos:

| Fecha | Nombre | Email | Propiedad | Mensaje | Departamento | Urgencia | Resumen | Respuesta_Sugerida |
|---|---|---|---|---|---|---|---|---|

**Recomendaciones de formato en la planilla:**
- Inmovilizar la fila 1.
- Validación de datos (desplegable) en `Departamento` (`Comercial`, `Mantenimiento`, `Administración`) y `Urgencia` (`Alta`, `Media`, `Baja`).
- Formato condicional en `Urgencia` (rojo claro para `Alta`, amarillo claro para `Media`, verde claro para `Baja`).
- Ajuste de texto (*wrap*) en `Mensaje`, `Resumen` y `Respuesta_Sugerida`.
- Dejar las filas desde la fila 2 en adelante vacías para que el nodo *Append Row* inserte los registros automáticamente.

En n8n, configurá una credencial **Google Sheets OAuth2 API** (habilitando *Google Sheets API* y *Google Drive API* en Google Cloud Console).

### 4. Bot de Telegram (urgencia Alta)
1. Creá un bot con [@BotFather](https://t.me/BotFather) mediante `/newbot` y guardá el **Access Token**.
2. Enviá un mensaje a tu bot (o agregalo al grupo operativo) y obtené el **Chat ID** con [@userinfobot](https://t.me/userinfobot) o desde `https://api.telegram.org/bot<TU_TOKEN>/getUpdates`.
3. En n8n, creá la credencial **Telegram API**.

### 5. Credencial de Gmail (urgencia Media / Baja)
1. Habilitá la **Gmail API** en Google Cloud Console y configurá las credenciales OAuth2.
2. En n8n, creá la credencial **Gmail OAuth2 API**.

---

## Instalación e importación en n8n

1. Descargá o cloná este repositorio.
2. En n8n, creá un workflow vacío, abrí el menú **`⋯`** (arriba a la derecha) y elegí **Import from File...**.
3. Seleccioná [`workflows/gestion-consultas-inmobiliaria.json`](workflows/gestion-consultas-inmobiliaria.json).
4. Reemplazá los placeholders sanitizados en cada nodo:

| Nodo | Qué configurar | Placeholder actual en el JSON |
|---|---|---|
| **Google Gemini Chat Model** | Credencial Google Gemini (PaLM) API | `REEMPLAZAR_CON_TU_CREDENTIAL_ID` |
| **Registrar en Google Sheets** | Credencial Google Sheets OAuth2 + URL de tu planilla | `REEMPLAZAR_CON_TU_CREDENTIAL_ID` / `TU_GOOGLE_SHEET_URL` |
| **Alerta Prioritaria (Telegram)** | Credencial Telegram API + tu Chat ID | `REEMPLAZAR_CON_TU_CREDENTIAL_ID` / `TU_TELEGRAM_CHAT_ID` |
| **Acuse de Recibo (Gmail)** | Credencial Gmail OAuth2 | `REEMPLAZAR_CON_TU_CREDENTIAL_ID` |

5. Guardá el flujo y probalo con **Test workflow** (o activalo con el switch **Active**).

---

## Casos de prueba sugeridos

Abrí la **Test URL** o **Production URL** del nodo **Formulario de Consultas** y verificá ambas ramas del `Switch`:

- **Caso Urgencia Alta (registra en Sheets + alerta inmediata en Telegram):**
  - *Propiedad:* `Depto 4B - Edificio Centro`
  - *Mensaje:* `Hay olor fuerte a gas en la cocina desde hace 20 minutos y no podemos cerrar bien la llave de paso.`
- **Caso Urgencia Media / Baja (registra en Sheets + acuse de recibo en Gmail):**
  - *Propiedad:* `Casa 12 - Barrio Norte`
  - *Mensaje:* `Hola, quería consultar cuándo se acredita el pago de las expensas de este mes y si me pueden enviar el recibo.`

---

## Seguridad y sanitización

El archivo [`workflows/gestion-consultas-inmobiliaria.json`](workflows/gestion-consultas-inmobiliaria.json) fue auditado y sanitizado antes de publicarse:
- Sin API keys, tokens OAuth, emails personales ni Chat IDs reales.
- Sin `pinData` ni datos de ejecuciones previas.
- Sin identificadores de instancia (`instanceId`) ni `webhookId` residuales en nodos de acción.
- El archivo `.gitignore` bloquea archivos `.env`, credenciales locales y el directorio `local-files/`.
