# Backend standards

- Define clear API contracts and stable error formats.
- Authenticate identity and authorize every protected operation server-side.
- Validate and normalize untrusted input.
- Apply rate limits and safe resource limits where appropriate.
- Use transactions for multi-step data integrity where supported.
- Keep secrets in environment/secret management, never source control.
- Log useful operational events without leaking secrets or sensitive payloads.
