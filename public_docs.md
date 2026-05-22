# Using your project over the API

This guide walks you from **creating a project** to **turn-by-turn messaging** over HTTP. It describes only what you need to configure and call—no implementation details.

---

## 1. Create an account and open the dashboard

1. Sign up or sign in.
2. Open the **Dashboard**.
3. Ensure billing or subscription requirements for your deployment are satisfied (if your host shows subscription or payment prompts, complete those first).

---

## 2. Create a project

1. On the Dashboard, start **New project** (or equivalent).
2. Enter a **project name**, **instructions** (how the assistant should behave), and choose a **model**.
3. Submit the form and wait until the project appears in your list.

You will use this project’s **ID** in every API URL. You can copy it from the project link when you open the project page (the long identifier in the address bar).

---

## 3. Open the project and (optional) add files

1. Open the project from the Dashboard (**View** or similar).
2. If you want answers grounded in your documents, **upload files** using the upload area on the project page and wait until each file shows as ready.

Uploaded material is tied to the **project**. Any API conversation that belongs to this project can use that same material, depending on your host’s behaviour.

---

## 4. Note your API base URL and project ID

- **Base URL** — The root address of your RagLLMS deployment (for example `https://www.example.com`). All paths below are appended to it.
- **Project ID** — The project’s unique id from the URL when viewing the project.

You will call:

- `POST {base}/api/{project_id}` — send a user message  
- `POST {base}/api/{project_id}/session` — start a **separate** API conversation thread (optional)  
- `POST {base}/api_tasks` — check whether a reply is ready and read the reply  

Replace `{base}` and `{project_id}` with your real values.

---

## 5. Get your API credentials (`client_id` and private key)

You need a **client id** for every integration. If you use **signed requests** (step 7), you also need a **private key** file on the machine that calls the API (your server, laptop, or Postman environment — never in a public web page).

1. Stay on the **project page** while logged in.
2. Find the **API** section.
3. Click **Generate Tokens**.
4. When the page shows **Your Client ID**, **copy and store it** in a safe place (password manager, team secrets, or your server’s configuration).
5. If a **private key** is shown (a long text block starting with `-----BEGIN PRIVATE KEY-----`), copy it **once** and save it as a file, e.g. `private_key.pem`. You will use this file to **create signatures**; you do **not** paste this key into the JSON body of API calls.

**Important:** The client id usually stays the same when you rotate keys; save it the first time you see it. If you lose the private key, follow your host’s UI to generate or activate keys again.

---

## 6. (Optional) Start a dedicated API conversation session

A **session** is a separate conversation thread for your project. It keeps API traffic off the default project chat while still using the **same project** (including uploaded files, when your host supports that). You create it **once**, then send every later message with the returned **session id**.

### When to use it

| Pattern | When to use it |
|--------|----------------|
| **Default thread** | Omit the session field on each message. Messages go to the same thread as the main project chat. |
| **Dedicated session** | Call the session endpoint **once**, then pass the returned **session id** on **every** message. Use this for a clean API-only thread per customer or workflow. |

---

### Request

| Item | Value |
|------|--------|
| **Method** | `POST` |
| **URL** | `{base}/api/{project_id}/session` |

**Example URL** (replace host and id with yours):

```text
https://www.example.com/api/3fa85f64-5717-4562-b3fc-2c963f66afa6/session
```

**Headers**

| Header | Value |
|--------|--------|
| `Content-Type` | `application/json` |

You do **not** need a browser login cookie for this call if you are calling from a server or script; the host validates the project and any security rules (whitelist, signing) on the request itself.

---

### JSON body — **without** signed requests

If **Public – Private keys** are **off** for this project, send a single JSON object with a **`payload`** property whose value is an **empty object**:

```json
{
  "payload": {}
}
```

That is the whole body: there is no separate “session name” field. The new thread inherits the project’s name and instructions from the project settings.

---

### JSON body — **with** signed requests

If **Public – Private keys** are **on**, you cannot send only `{ "payload": {} }`. You must follow the signing steps in **section 7** first, then send a body like this:

```json
{
  "client_id": "<your client id from step 5>",
  "payload": {},
  "signature": "<base64-encoded signature, not the private key>"
}
```

- **`client_id`** — Same UUID you saved in step 5.  
- **`payload`** — For session creation, use `{}` (empty object).  
- **`signature`** — A base64 string you **compute on your computer** from `payload` and your private key file. It is **not** the PEM private key text.

If any of these are wrong or missing, the host returns an error and **no** new session is created. See **section 7** for the full signing walkthrough (Python, Postman, and common mistakes).

---

### Examples (unsigned)

**curl**

```bash
curl -sS -X POST "https://www.example.com/api/YOUR_PROJECT_ID/session" \
  -H "Content-Type: application/json" \
  -d '{"payload":{}}'
```

**JavaScript (`fetch`)**

```javascript
const base = "https://www.example.com";
const projectId = "YOUR_PROJECT_ID";

const res = await fetch(`${base}/api/${projectId}/session`, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ payload: {} }),
});

const data = await res.json();
console.log(res.status, data);
```

**Python (`requests`)**

```python
import requests

base = "https://www.example.com"
project_id = "YOUR_PROJECT_ID"

r = requests.post(
    f"{base}/api/{project_id}/session",
    json={"payload": {}},
    timeout=60,
)
print(r.status_code, r.json())
```

---

### Examples (signed)

Use these when **Public – Private keys** is **on**. Replace placeholders with your real `base`, `project_id`, `client_id`, and path to `private_key.pem`.

**Python (`requests`) — create session**

```python
import json
import base64
import requests
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import padding

base = "https://www.example.com"
project_id = "YOUR_PROJECT_ID"
client_id = "YOUR_CLIENT_ID"

with open("private_key.pem", "rb") as f:
    private_key = serialization.load_pem_private_key(f.read(), password=None)

inner = {}
canonical = json.dumps(inner, separators=(",", ":")).encode("utf-8")
sig = private_key.sign(canonical, padding.PKCS1v15(), hashes.SHA256())

body = {
    "client_id": client_id,
    "payload": inner,
    "signature": base64.b64encode(sig).decode("ascii"),
}

r = requests.post(f"{base}/api/{project_id}/session", json=body, timeout=60)
print(r.status_code, r.json())
```

**Python (`requests`) — send a message on a session**

```python
inner = {
    "message": "Hello, what can you help with?",
    "conversation_session_id": "YOUR_SESSION_ID_HEX",
}
canonical = json.dumps(inner, separators=(",", ":")).encode("utf-8")
sig = private_key.sign(canonical, padding.PKCS1v15(), hashes.SHA256())

body = {
    "client_id": client_id,
    "payload": inner,
    "signature": base64.b64encode(sig).decode("ascii"),
}

r = requests.post(f"{base}/api/{project_id}", json=body, timeout=60)
print(r.status_code, r.json())  # contains task_id
```

Reuse the same `private_key` loading and signing lines for every signed call; only `inner` changes.

**JavaScript (`fetch`) — create session**

Run in **Node.js 18+** (not in a browser — the private key must stay on your server).

```javascript
import { readFileSync } from "fs";
import { createSign } from "crypto";

const base = "https://www.example.com";
const projectId = "YOUR_PROJECT_ID";
const clientId = "YOUR_CLIENT_ID";
const privateKeyPem = readFileSync("private_key.pem", "utf8");

const inner = {};
const canonical = JSON.stringify(inner);
const sign = createSign("RSA-SHA256");
sign.update(canonical, "utf8");
sign.end();
const signature = sign.sign(privateKeyPem, "base64");

const res = await fetch(`${base}/api/${projectId}/session`, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ client_id: clientId, payload: inner, signature }),
});

console.log(res.status, await res.json());
```

**JavaScript (`fetch`) — send a message (signed)**

```javascript
const inner = {
  message: "Hello, what can you help with?",
  conversation_session_id: "YOUR_SESSION_ID_HEX",
};
const canonical = JSON.stringify(inner);
const sign = createSign("RSA-SHA256");
sign.update(canonical, "utf8");
sign.end();
const signature = sign.sign(privateKeyPem, "base64");

const res = await fetch(`${base}/api/${projectId}`, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ client_id: clientId, payload: inner, signature }),
});

console.log(res.status, await res.json());
```

**curl**

`curl` cannot sign requests by itself. Either use the Python examples above, or generate the body once and pass it to curl:

```bash
# From the project directory where private_key.pem lives:
BODY=$(python3 -c "
import json, base64, sys
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import padding

client_id = 'YOUR_CLIENT_ID'
with open('private_key.pem', 'rb') as f:
    key = serialization.load_pem_private_key(f.read(), password=None)
inner = {}
canonical = json.dumps(inner, separators=(',', ':')).encode()
sig = key.sign(canonical, padding.PKCS1v15(), hashes.SHA256())
print(json.dumps({
    'client_id': client_id,
    'payload': inner,
    'signature': base64.b64encode(sig).decode('ascii'),
}))
")

curl -sS -X POST "https://www.example.com/api/YOUR_PROJECT_ID/session" \
  -H "Content-Type: application/json" \
  -d "$BODY"
```

Change `inner = {}` in the inline Python to `inner = {'message': '...', 'conversation_session_id': '...'}` when calling the message endpoint instead of `/session`.

**Postman**

See section 7 — **Postman (signed requests)** for environment variables and the Pre-request Script.

---

### Successful response

When the call succeeds, the host returns HTTP **200** and a JSON object similar to:

```json
{
  "status": "success",
  "message": "New conversation created",
  "session_id": "a1b2c3d4e5f6789012345678abcdef01",
  "instruction_task_id": "9f8e7d6c-5b4a-3210-fedc-ba9876543210"
}
```

| Field | What to do with it |
|--------|---------------------|
| **`session_id`** | **Required for messaging.** Save it and send it on every user message as **`conversation_session_id`** (some hosts also accept the alias **`session_id`** inside the message payload—check the technical reference). |
| **`instruction_task_id`** | **Optional.** Identifies background work that applies your project instructions to the new thread. You can ignore it, or poll it like any other task (see below) before sending the first user message. |
| **`status` / `message`** | Human-readable success indicators; rely on **`session_id`** for integration logic. |

If **`instruction_task_id`** is present, recommended flow:

1. Poll **`POST {base}/api_tasks`** with `task_id` = `instruction_task_id` and your **`client_id`** (same as in step 5) until the status is **success** or **failure**.  
2. On **success**, send your first user message. On **failure**, fix configuration or open a support ticket; the session may still exist, but behaviour may be incomplete.

---

### Errors you might see

Responses are usually JSON with a **`status`** of `"error"` and a **`message`** explaining the problem. Typical cases:

| Situation | What it means |
|-----------|----------------|
| Wrong or unknown **project id** | The URL does not match a project. |
| **Whitelist** enabled and your IP or origin is not listed | Add your server’s public IP or your app’s origin to the whitelist on the project page, then retry. |
| **Signing** enabled but **`client_id`**, **`signature`**, or payload format is wrong | Regenerate or verify keys; follow the technical signing guide byte-for-byte. |
| Missing **`payload`** or **`payload`** is not an object | Use `{ "payload": {} }` at minimum for unsigned session creation. |

Always check the HTTP status code as well as the JSON **`message`** when debugging.

---

### After the session exists

1. Store **`session_id`** in your app (database, cache, or session store keyed to your end-user).  
2. For **each** user turn, call **`POST {base}/api/{project_id}`** (see section 8) and include **`conversation_session_id`** set to that **`session_id`**.  
3. Do **not** call **`/session`** again for the same logical chat unless you intentionally want a **new** empty thread.

---

## 7. (Optional) Security and callbacks

Configure these on the **project page** using the **Project controls** panel (exact labels may match your skin: Security, Whitelist, Public–Private keys, Callback URLs).

### Whitelist

If you enable **whitelist**, list the **caller IP addresses** and/or **web origins** your API clients will use. Requests that do not match will be rejected.

### Signed requests (public / private keys) — full walkthrough

Enable **Public – Private keys** in project controls only after you have saved **`client_id`** and **`private_key.pem`** from step 5.

#### What you are doing

For each API call to **create a session** or **send a message**, you:

1. Decide the **inner payload** (same fields as when signing is off).
2. Turn that object into a **compact JSON text** (no extra spaces).
3. Sign that text with your **private key** file.
4. Send **`client_id`**, **`payload`**, and the base64 **`signature`** together in one JSON body.

The server checks the signature using the **public key** it already stored for your `client_id`. Your private key never travels over the network.

#### Inner payload vs full HTTP body

| Part | Example (create session) |
|------|---------------------------|
| **Inner `payload` only** (what you sign) | `{}` |
| **Full HTTP body** (what you POST) | `{ "client_id": "…", "payload": {}, "signature": "…" }` |

Do **not** put `client_id` or `signature` inside `payload`. Do **not** put your PEM private key in the `signature` field.

#### Step-by-step (every signed call)

1. **Build `payload`** — e.g. `{}` for a new session, or `{ "message": "Hello", "conversation_session_id": "…" }` for a message.
2. **Serialize** — compact JSON with no spaces after commas or colons. For an empty session, the exact string is `{}`.
3. **Sign** — RSA with SHA-256 (your language’s “RSA-SHA256” or “SHA256withRSA” with PKCS#1 v1.5 padding) over the UTF-8 bytes of that string.
4. **Encode** — base64-encode the binary signature; put the result in the top-level `"signature"` field.
5. **POST** — `Content-Type: application/json` with `client_id`, `payload`, and `signature` at the top level.

**Polling (`POST …/api_tasks`) is not signed** — only send `payload` with `task_id` and `client_id` there.

#### Copy-paste examples

Ready-to-run signed examples (session, message, JavaScript, curl) are in **section 6 — Examples (signed)**. The helper below avoids repeating signing code in your own app.

#### Reusable Python helper

Install once: `pip install cryptography requests`

```python
import json
import base64
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import padding


def sign_api_body(client_id: str, inner_payload: dict, private_key_path: str = "private_key.pem") -> dict:
    with open(private_key_path, "rb") as f:
        private_key = serialization.load_pem_private_key(f.read(), password=None)
    canonical = json.dumps(inner_payload, separators=(",", ":")).encode("utf-8")
    sig = private_key.sign(canonical, padding.PKCS1v15(), hashes.SHA256())
    return {
        "client_id": client_id,
        "payload": inner_payload,
        "signature": base64.b64encode(sig).decode("ascii"),
    }
```

Usage:

```python
import requests

base = "https://www.example.com"
project_id = "YOUR_PROJECT_ID"
client_id = "YOUR_CLIENT_ID"

# Create session
r = requests.post(
    f"{base}/api/{project_id}/session",
    json=sign_api_body(client_id, {}),
    timeout=60,
)
session_id = r.json()["session_id"]

# Send message on that session
r = requests.post(
    f"{base}/api/{project_id}",
    json=sign_api_body(
        client_id,
        {"message": "Hello", "conversation_session_id": session_id},
    ),
    timeout=60,
)
print(r.json()["task_id"])
```

#### Postman (signed requests)

1. Create an **Environment** with:

   | Variable | Value |
   |----------|--------|
   | `base_url` | e.g. `http://127.0.0.1:8000` |
   | `project_id` | your project UUID |
   | `client_id` | your client UUID |
   | `private_key` | full PEM (`-----BEGIN PRIVATE KEY-----` …), with real line breaks or `\n` between lines |

2. On the request (or collection), open **Pre-request Script** and paste:

```javascript
const crypto = require("crypto");

function loadPrivateKey() {
    let pem = pm.environment.get("private_key");
    if (!pem) throw new Error("Set private_key in the active environment");
    if (pem.includes("\\n")) pem = pem.replace(/\\n/g, "\n");
    return pem;
}

function signPayload(innerPayload) {
    const canonical = JSON.stringify(innerPayload);
    const sign = crypto.createSign("RSA-SHA256");
    sign.update(canonical, "utf8");
    sign.end();
    return sign.sign(loadPrivateKey(), "base64");
}

// Edit per request: {} for session, or { message: "...", conversation_session_id: "..." }
const innerPayload = {};

const body = {
    client_id: pm.environment.get("client_id"),
    payload: innerPayload,
    signature: signPayload(innerPayload),
};

pm.request.body.update(JSON.stringify(body));
pm.request.headers.upsert({ key: "Content-Type", value: "application/json" });
```

3. **Create session:** `POST {{base_url}}/api/{{project_id}}/session` — keep `innerPayload = {}`.
4. **Send message:** `POST {{base_url}}/api/{{project_id}}` — set `innerPayload` to your message and `conversation_session_id`.
5. Click **Send**. The script builds the signed JSON body; you do not paste the private key into the Body tab.

#### Mistakes that cause errors

| What went wrong | Typical error |
|-----------------|---------------|
| Pasted the **private key** into the JSON body | `Invalid JSON` or `Invalid signature encoding` |
| Put `client_id` / `signature` **inside** `payload` | `Missing client_id or signature` |
| Sent the PEM as `signature` instead of signing first | `invalid signature` |
| Signed a different object than the `payload` in the body | `invalid signature` |

For byte-level rules, Postman scripts, and a reusable `sign_api_body()` helper, see the **technical API reference** (`api_docs.md`) section **RSA request signing (step-by-step)**.

### Callbacks

If you enter **callback URLs** and save (**Update**), your host may **POST** the assistant’s reply to your URL when a message finishes, so you do not have to poll. Callback behaviour is only active when callbacks are configured and enabled for the project as your host defines it.

---

## 8. Turn-based messaging (one user message → one assistant reply)

Each **turn** looks like this:

### Step A — Send the user message

1. Send `POST {base}/api/{project_id}` with JSON.
2. Include in the **inner** `payload`:
   - **`message`** — the user’s text (required).
   - **`conversation_session_id`** — only if you created a session in step 6; use the saved **`session_id`**. Omit this field to use the default project thread.

3. **Unsigned:** send `{ "payload": { "message": "…", … } }` only.

   **Signed:** sign the inner object and send top-level **`client_id`**, **`payload`**, and **`signature`**. Example:

   ```json
   {
     "client_id": "YOUR_CLIENT_ID",
     "payload": {
       "message": "What is in the uploaded files?",
       "conversation_session_id": "a1b2c3d4e5f6789012345678abcdef01"
     },
     "signature": "<base64 from your signing script>"
   }
   ```

   Full Python, JavaScript, and curl patterns: **section 6 — Examples (signed)** and **section 7 — Reusable Python helper**.

4. Read the response. On success it contains a **`task_id`**. Save it for this turn.

### Step B — Wait for the assistant reply

Choose **polling**, **callback**, or both.

**Polling**

1. Repeatedly send `POST {base}/api_tasks` with JSON that includes:
   - **`task_id`** — the value from step A  
   - **`client_id`** — the value from step 5  

2. Until the status indicates **finished successfully** or **failed**, wait a few seconds between attempts (your app should back off rather than hammering the server).

3. When the status is **success**, the response includes the assistant’s **message** (formatted for display according to your host).

**Callback**

If callbacks are configured, your server receives the outcome when it is ready. Match the **`task_id`** in the callback to the turn you are tracking.

### Step C — Next turn

For the **next** user message:

- Use the **same** `conversation_session_id` if you are in a dedicated session (or keep omitting it for the default thread).
- Do **not** send the next user message until you have finished step B for the current **`task_id`**, unless you intentionally want overlapping requests.

Repeat **Step A → Step B** for each turn until the conversation is done (your product decides when to stop).

---

## 9. Session setup reminder

Waiting for **`instruction_task_id`** before the first user message is described under **section 6 — Successful response**. You use the same **`api_tasks`** polling flow as for normal replies (section 8, Step B).

---

## 10. Quick checklist

- [ ] Project created; **project id** noted  
- [ ] Files uploaded (if needed)  
- [ ] **Generate Tokens** used; **client id** (and private key if signing) stored  
- [ ] Whitelist / signing / callbacks configured if required  
- [ ] (Optional) **Session** created via **`POST …/session`**; **`session_id`** stored; optional poll of **`instruction_task_id`** (section 6)  
- [ ] Each turn: **POST …/api/{project_id}** → **task id** → poll **api_tasks** or receive **callback** → then next message  

---

## Further reading

- **Signed request examples** — section **6 (Examples signed)** and section **7 (Signed requests)** in this guide.
- **Technical API reference** (`api_docs.md`) — endpoint details, polling tutorial, extended signing notes, and error tables.
