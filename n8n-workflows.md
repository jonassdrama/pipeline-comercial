# n8n Workflows — Pipeline Comercial

Necesitas crear **5 workflows** en tu n8n. Todos son webhooks simples.
El Google Sheet ID es: `1ybtyLtMCy5ouk6wv2ITDsF3xkBqoRAomW3H2WzXYEwQ`

---

## Estructura del Google Sheet

Crea una hoja llamada **"Pipeline"** con estas columnas (fila 1 = cabeceras):

| A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| id | empresa | contacto | cargo | email | telefono | origen | etapa | valor | servicio | resumen | pasos | accion | fechaAccion | score | notas | asignado | creado | actualizado | alertas |

---

## Workflow 1 — Analizar reunión
**Webhook path:** `/webhook/pipeline-analiza`  
**Método:** POST

### Nodos:
1. **Webhook** — POST, path: `pipeline-analiza`, respuesta: "Last Node"
2. **OpenAI** — Chat model (GPT-4o recomendado)
   - System prompt:
   ```
   Eres un asistente de CRM comercial. Analiza las notas de reunión y extrae un JSON estructurado con estos campos exactos:
   {
     "empresa": "nombre de la empresa",
     "contacto": "nombre del contacto principal",
     "cargo": "cargo del contacto",
     "email": "email si se menciona",
     "telefono": "teléfono si se menciona",
     "servicio": "servicio o producto de interés",
     "valor": numero_estimado_en_euros_o_null,
     "etapa": "prospeccion|contacto|propuesta|negociacion|ganado|perdido",
     "resumen": "resumen ejecutivo de la reunión en 2-3 frases",
     "pasos": "próximos pasos acordados",
     "accion": "próxima acción concreta a realizar",
     "fechaAccion": "fecha en formato YYYY-MM-DD si se menciona, si no null",
     "score": numero_del_1_al_10_indicando_probabilidad_de_cierre
   }
   Devuelve SOLO el JSON, sin markdown ni texto adicional.
   ```
   - User message: `={{ $json.body.notes }}`
3. **Code** — Parse JSON del output de OpenAI:
   ```javascript
   const raw = $input.first().json.message.content;
   try {
     const result = JSON.parse(raw);
     return [{ json: { result } }];
   } catch(e) {
     return [{ json: { result: { resumen: raw } } }];
   }
   ```
4. **Respond to Webhook** — Body: `={{ JSON.stringify($json) }}`

---

## Workflow 2 — Obtener todos los leads
**Webhook path:** `/webhook/pipeline-leads`  
**Método:** GET

### Nodos:
1. **Webhook** — GET, path: `pipeline-leads`
2. **Google Sheets** — Operation: Read rows, Sheet: "Pipeline", Return all rows
3. **Code** — Limpiar datos:
   ```javascript
   const rows = $input.all().map(item => item.json);
   return [{ json: { leads: rows } }];
   ```
4. **Respond to Webhook** — Body: `={{ JSON.stringify($json) }}`

---

## Workflow 3 — Guardar nuevo lead
**Webhook path:** `/webhook/pipeline-guardar`  
**Método:** POST

### Nodos:
1. **Webhook** — POST, path: `pipeline-guardar`
2. **Google Sheets** — Operation: Append row, Sheet: "Pipeline"
   - Mapear cada columna al campo del body correspondiente:
     - id → `{{ $json.body.id }}`
     - empresa → `{{ $json.body.empresa }}`
     - ... (un campo por columna)
3. **Respond to Webhook** — `{ "ok": true }`

---

## Workflow 4 — Actualizar lead existente
**Webhook path:** `/webhook/pipeline-actualizar`  
**Método:** POST

### Nodos:
1. **Webhook** — POST, path: `pipeline-actualizar`
2. **Google Sheets** — Operation: Update row
   - Lookup column: `id`
   - Lookup value: `{{ $json.body.id }}`
   - Actualizar todos los campos igual que en guardar
3. **Respond to Webhook** — `{ "ok": true }`

---

## Workflow 5 — Eliminar lead
**Webhook path:** `/webhook/pipeline-eliminar`  
**Método:** POST

### Nodos:
1. **Webhook** — POST, path: `pipeline-eliminar`
2. **Google Sheets** — Operation: Delete row
   - Lookup column: `id`
   - Lookup value: `{{ $json.body.id }}`
3. **Respond to Webhook** — `{ "ok": true }`

---

## Configuración CORS en n8n

Para que el frontend pueda llamar a los webhooks desde el navegador, 
añade en la configuración de cada webhook de n8n:
- **Allowed Origins:** `*` (o la URL específica del site en Render)
- **Response Mode:** When Last Node Finishes

---

## Deploy en Render

1. Sube la carpeta `Pipeline Comercial` a un repositorio GitHub
2. En Render → New → Static Site
3. Build command: (vacío)
4. Publish directory: `.`
5. Una vez desplegado, configura la URL de n8n en el botón "Config" de la app
