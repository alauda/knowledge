---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Alauda Hyperflux fails after the LLM key is changed because the LLM Base URL lacks the v1 path on ACP

## Issue

Alauda Hyperflux, the platform's chat assistant, returns an error to every question after its backend large language model (LLM) settings were edited, typically after the LLM API key was replaced with a new one. The error shown in the chat can be, for example:

```text
No generation chunks were returned
```

In the Hyperflux configuration form (**Update Alauda Hyperflux**), the settings are:

- `LLM 类型` (LLM type): `openai`
- `LLM Model Name`: the model served by the LLM service
- `LLM Base URL`: the root address of the LLM service, for example `https://<llm-host>/`, with no `v1` path segment, while the example value of the field ends with `/v1`

The new API key itself is valid.

## Root Cause

### Cause 1: the LLM Base URL for the openai LLM type does not end with /v1

With the LLM type `openai`, Hyperflux talks to the LLM through the OpenAI-compatible API, and `LLM Base URL` must be the base of that API, which ends with `/v1` (as in the field's example value, `https://<llm-host>/v1`). OpenAI-compatible clients add the operation path, such as `/chat/completions`, directly to the base URL. When the base URL stops at the service root, the requests go to paths the LLM service does not serve, and Hyperflux gets no generated answer. Re-entering the settings to change the key is a common moment for the `v1` segment to be lost.

## Resolution

### Cause 1: the LLM Base URL for the openai LLM type does not end with /v1

1. Confirm the correct base URL from a machine that can reach the LLM service (see Diagnostic Steps): `https://<llm-host>/v1/models` with the new key returns the model list, and `https://<llm-host>/models` does not.

2. Open the Hyperflux configuration form (**Update Alauda Hyperflux**) and note the current values so you can restore them.

3. Change `LLM Base URL` so that it ends with the API version path, for example from `https://<llm-host>/` to `https://<llm-host>/v1`. Leave `LLM 类型` (LLM type) set to `openai`, and keep the new API key and the model name.

   > **Warning:** The base URL is used for every Hyperflux conversation, so a wrong value breaks the assistant for all users. Precondition: only when the LLM type is `openai`, the current base URL has no `/v1` segment, and the check in step 1 shows that `<base-url>/v1/models` answers. Rollback: enter the base URL noted in step 2 again.

4. Save the form and ask Hyperflux a question again. It answers normally.

## Diagnostic Steps

1. Check the base URL and the key against the OpenAI-compatible API of the LLM service. Use the same values as in the Hyperflux form:

   ```bash
   curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer <api-key>" https://<llm-host>/v1/models
   curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer <api-key>" https://<llm-host>/models
   ```

   Expected for this cause: the `/v1/models` request returns `200`, and the request without `v1` does not return a model list (for example `404`).

2. Confirm the model name in the form is one the service lists:

   ```bash
   curl -s -H "Authorization: Bearer <api-key>" https://<llm-host>/v1/models
   ```

   Expected: the response is JSON whose `data[].id` values include the `LLM Model Name` from the form. A missing model is a different problem: correct the model name.

3. Rule out the key. If `/v1/models` returns `401` or `403`, the API key is wrong or lacks access; fix the key rather than the base URL.
