# Architecture / Arquitectura

Conceptual overview, pending verification against the private implementation. / Vista conceptual pendiente de contrastar con la implementación privada.

```mermaid
flowchart TD
    A[PWA client] --> B[Cloudflare Workers]
    B --> C[D1 metadata]
    B --> D[R2 file storage]
    B --> E[AI and transcription services]
```

This diagram intentionally omits internal endpoints, credentials, schemas and deployment identifiers.
