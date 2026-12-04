# Security checklist

Read the changed code as an attacker who controls every input crossing a trust boundary. Category `security`. Report only a path from an attacker-controlled input to the harm, and name both in `issue`.

1. Injection: untrusted input reaching SQL, shell, HTML, file paths, or outbound URLs without parameterization, encoding, or validation.
2. Access control: a new endpoint or action without authentication or authorization, including another user's records; an unguessable ID treated as authorization; a Server Action or route handler without an auth check.
3. Secrets: secrets in code, logs, or error messages; a token or signature compared with `==`; tokens or nonces from a non-CSPRNG source.
4. Webhooks: no signature verification, no replay check, no idempotency on the event ID.
5. Deserialization: untrusted data into `pickle`, `yaml.load`, `BinaryFormatter`, Newtonsoft `TypeNameHandling` other than `None`.
6. CI: `pull_request_target` or `workflow_run` running the untrusted head; `${{ }}` event data interpolated into `run:` instead of `env:`.
7. LLM output stored, rendered as HTML, fetched as a URL, or run as code or a query without validation.
8. A dependency the diff adds whose exact name doesn't exist in the registry.
9. Frontend sinks: `dangerouslySetInnerHTML`, `innerHTML`, `v-html`, or raw-HTML Markdown on unsanitized data; `href`/`src` from user data without a scheme check; auth tokens in `localStorage`; a `message` handler without an `event.origin` check; a redirect to a `returnTo` parameter without an allowlist.
