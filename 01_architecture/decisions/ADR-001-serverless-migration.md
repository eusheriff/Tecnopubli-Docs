# ADR 001: Adoption of Cloudflare Workers and Serverless Architecture

**Status**: Accepted  
**Date**: 2026-01-17  
**Author**: Engineering Team  

## Context

The initial prototype utilized a mix of Express.js (monolith) and Google Cloud Functions. As traffic scaled, we faced two critical challenges:
1.  **Cost unpredictability**: Idle instances on GCP incurred costs.
2.  **Latency**: Cold starts on Google Functions degraded user experience for real-time chat.
3.  **Complexity**: Managing distinct deployment pipelines for separate backends.

## Decision

We decided to migrate and consolidate the entire backend logic to **Cloudflare Workers**.

## Rationale

*   **Performance**: Workers run on V8 isolates at the edge, eliminating cold starts almost entirely.
*   **Cost Efficiency**: Request-based pricing model aligns perfectly with our "scale-to-zero" requirement.
*   **Developer Experience**: Unified TypeScript codebase sharing types between frontend and backend.
*   **Integration**: Native integration with D1 (Database) and KV (Cache) simplifies the stack.

## Consequences

### Positive
*   Reduced monthly infrastructure costs by ~85%.
*   Global low-latency availability out of the box.
*   Simplified CI/CD pipeline (single `wrangler.toml`).

### Negative
*   **Execution Time limits**: Workers have strict CPU time limits (though sufficient for our event-driven needs). Long-running tasks were offloaded to Queues.
*   **Node.js Compatibility**: Some Node-specific libraries required polyfills or replacements.

---

## Compliance
This decision complies with our "Efficiency First" engineering principle.
