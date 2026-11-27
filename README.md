# Academia Horizonte — Asistente inteligente de atención al estudiante

**Cuarto entregable avanzado | Automatización con n8n e inteligencia artificial**

## 1. Descripción del proyecto

Sistema de asistencia automatizada para una academia de tecnología e informática. Procesa consultas recibidas por correo electrónico, identifica su intención, deriva tareas a subworkflows especializados, registra las interacciones y prepara borradores de respuesta para revisión. Integra un CRM y notificaciones internas mediante Slack.

## 2. Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| n8n Cloud | Orquestación del workflow y subworkflows |
| Groq — `openai/gpt-oss-20b` | Detección de spam, clasificación y consolidación de memoria |
| Gmail | Recepción de consultas y creación de borradores |
| Google Sheets | Persistencia de memoria y registro de operaciones |
| HubSpot | Búsqueda y creación de contactos |
| Slack | Notificación interna de procesamiento |
| OAuth2 | Autorización de integraciones externas |

## 3. Arquitectura

```mermaid
flowchart TD
 A[Gmail Trigger] --> B[Normalización de entrada]
 B --> C{Filtro de respuestas automáticas}
 C -->|Coincidencia| X[Descartar]
 C -->|Sin coincidencia| D[LLM detectar spam]
 D --> E{Es spam}
 E -->|Sí| X
 E -->|No| F[Buscar memoria]
 F --> G[Agente Triage + Structured Output Parser]
 G --> H{Confidence score}
 H -->|Alta| I{Intent}
 H -->|Media| J[Chat2: solicitar reformulación]
 H -->|Baja| K[HITL - Revision humana y Chat]
 I -->|Courses| L[Worker Cursos]
 I -->|enrollments| M[Worker Preinscripciones]
 I -->|Otros| N[Chat3: derivación a asesor]
 L --> O[Normalizar respuesta]
 M --> O
 O --> P[Registrar logs]
 P --> Q[Consolidar memoria]
 Q --> R[Guardar memoria]
 R --> S[Buscar contacto HubSpot]
 S --> T{Existe contacto}
 T -->|No| U[Crear contacto]
 T -->|Sí| V[Crear borrador Gmail]
 U --> V
 V --> W[Notificar en Slack]
```

El diagrama representa las conexiones del workflow exportado, no una certificación de funcionamiento de todas las ramas.

## 4. Funcionamiento

1. **Recepción:** Gmail Trigger consulta nuevos correos cada minuto, con salida detallada (`simple: false`).
2. **Normalización:** `entrada limpia` prepara el cuerpo, asunto, identificadores y datos del usuario.
3. **Filtrado:** reglas determinísticas para respuestas automáticas y un LLM que devuelve `true` o `false` para spam.
4. **Memoria:** búsqueda en `Memoria_pers` por identificador de sesión.
5. **Triage:** clasificación mediante Groq y Structured Output Parser.
6. **Derivación:** confianza alta (>= 4), media (>= 3, tras la regla alta) o baja (resto). La rama alta deriva por intención.
7. **Workers:** ejecución síncrona del subworkflow correspondiente, esperando su resultado.
8. **Persistencia:** normalización de respuesta, registro de logs y consolidación de memoria.
9. **CRM:** búsqueda por email en HubSpot; si no existe el contacto, creación con la propiedad personalizada `ultimo_mensaje`.
10. **Salida:** creación de borrador en Gmail y notificación al canal `todo-test` de Slack. No se envía automáticamente el correo al estudiante.

## 5. Agente Triage y contrato de datos

El agente no realiza operaciones ni responde directamente al estudiante. Clasifica consultas sobre cursos (`Courses`), preinscripciones (`enrollments`) y solicitudes fuera de alcance (`unsupported`). No debe inventar datos personales ni autorizar descuentos, pagos o becas.

Ejemplo ilustrativo compatible con los campos del Structured Output Parser:

```json
{
  "intent": "courses",
  "student_name": "",
  "student_email": "",
  "request": "Consultar precio y requisitos del curso de n8n",
  "confidence_score": 5
}
```

La confianza utiliza una escala de 0 a 5. El ejemplo original del parser usa `cursos`, mientras que el Switch compara con `courses` sin distinguir mayúsculas. El prompt contiene la variante `confiden_score`.

### Subworkflows

| Worker | Entradas | Resultado esperado por el padre |
|---|---|---|
| `Agente Worker - Courses` | `chatInput` (solicitud extraída) | `status`, `respuesta`, `worker` |
| `Worker Preinscripciones` | `chatInput`, `student-email`, `student-name` | `status`, `Respuesta`, `worker` |

Los handoffs normalizan la respuesta de ambos Workers. Sus implementaciones internas no están incluidas en el JSON principal y deben importarse por separado.

## 6. Persistencia y trazabilidad

### Hoja `logs`

Operación Append or Update Row, clave de coincidencia `request_id`. Todos los campos están declarados como string en n8n.

| Campo | Descripción |
|---|---|
| `request_id` | Identificador `CLASE2-` seguido del ID de ejecución |
| `fecha` | Timestamp ISO de la ejecución |
| `consulta` | Mensaje original |
| `intent` | Intención clasificada |
| `worker` | Worker responsable |
| `status` | Estado devuelto por el Worker |
| `respuesta` | Respuesta propuesta |

### Hoja `Memoria_pers`

Operación Append or Update Row, clave `Session_ID`. Todos los campos están declarados como string.

| Campo | Finalidad |
|---|---|
| `Session_ID` | Identificador de sesión |
| `email` | Correo del usuario |
| `user_name` | Nombre del usuario |
| `snippet` | Último mensaje |
| `fecha` | Fecha local de Buenos Aires (`yyyy-MM-dd`) |
| `hora` | Hora de la interacción |
| `chat_history` | Resumen consolidado |

El consolidador utiliza temperatura 0 y solicita un resumen de hasta 600 caracteres, sin secretos, distinguiendo borradores de mensajes enviados. En el export, `chat_history` recibe la hora local y `hora` recibe el timestamp ISO. La búsqueda utiliza `session_ID` y la escritura `Session_ID`, en documentos distintos.

## 7. Credenciales e integraciones OAuth2

Configurar las credenciales desde el gestor de credenciales de n8n. El export contiene referencias a credenciales, no los tokens OAuth2 necesarios para reutilizarlas.

| Servicio | Credencial en n8n | Autenticación |
|---|---|---|
| Gmail | `Gmail account` | Gmail OAuth2 |
| Google Sheets | `Google Sheets account` | Google Sheets OAuth2 API |
| HubSpot | `HubSpot account` | HubSpot OAuth2 API |
| Slack | `Slack account` | Slack OAuth2 API |
| Groq | `Groq account` | API Key |

### Configuración OAuth2 de Slack

Datos observados en la captura de configuración:

| Parámetro | Valor |
|---|---|
| Credential name | `Slack account` |
| Credential type | `Slack OAuth2 API` |
| Connection mode | `Managed OAuth2 (recommended)` |
| Connection status | Connected |
| Connected as | `U0CMG5SEQMC` |
| Allowed HTTP Request Domains | `None` |
| Signature Secret | Sin valor visible |
| Canal configurado en el workflow | `todo-test` |

![Configuración OAuth2 de Slack](docs/slack-oauth.png)

La captura muestra una conexión autorizada en la instancia original. No muestra access tokens, refresh tokens, client secrets ni los scopes concedidos. La lista efectiva de scopes no está disponible en el material adjunto.

## 8. Configuración de entrada

| Campo | Origen en el export |
|---|---|
| `chatinput` | `text` del correo |
| `session_id` | `to.value[0].address` |
| `user_name` | `to.value[0].name` |
| `suject` | `subject` |
| `email` | `to.value[0].address` |
| `thread_Id` | `threadId` |
| `request_id` | Prefijo `GMAIL-` e ID del mensaje |

## 9. Configuración de ejecución

- Workflow: `4to entregable avanzado`.
- Nodos: 34.
- Orden de ejecución: `v1`.
- Modo binario: `separate`.
- Estado en el export: `active: false`.
- Los subworkflows se invocan con `waitForSubWorkflow: true`.
- La rama de confianza baja contiene un nodo No Operation denominado `HITL - Revision humana`, seguido de un nodo Chat.
- La rama de confianza media contiene `Chat2`; la salida de intención no contemplada contiene `Chat3`.

## 10. Alcance de la documentación

Documentación basada en el JSON del workflow principal y la captura de la credencial Slack OAuth2. No incluye las implementaciones internas de los Workers, los valores secretos de autenticación ni resultados de pruebas de ejecución. El estado de conexión OAuth corresponde a la captura adjunta.
