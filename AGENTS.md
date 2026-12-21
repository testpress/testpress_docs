# Agent guidelines

## Purpose

- Write public-facing Testpress documentation for external developers integrating with Testpress.
- Document the public API contract, not the internal implementation. Assume readers do not know the Testpress codebase.
- Optimize for accuracy, clarity, consistency, and ease of integration.

## Verify before documenting

- When accessible, inspect the corresponding endpoint implementation in the sibling `testpress_python` repository.
- Verify the endpoint, HTTP method, authentication and permissions, supported parameters, response fields and types, pagination, filtering, and relevant behavior.
- Use implementation details to check accuracy; do not reproduce internal names or structure in the docs. Do not infer behavior from similar endpoints or API versions.
- Never invent parameters, fields, validation rules, errors, or example behavior. If the implementation is unavailable or behavior cannot be verified, tell the user explicitly instead of guessing.

## Public documentation boundaries

- Explain consumer-facing behavior and business rules in plain language.
- Do not expose internal model, serializer, view, class, function, database, ORM, source-path, GitHub, architecture, infrastructure, job, or permission-checking details.
- Do not publish internal discussions, customer-specific requirements, tickets, development history, bugs, technical debt, speculative edge cases, credentials, secrets, real customer data, or PII.
- Do not conceal externally relevant limitations or misrepresent actual behavior.

## Endpoint content

Follow the conventions of the relevant section and API version. Include only useful sections, as applicable:

- purpose; method and URL; authentication; URL, query, and body parameters;
- required versus optional fields; request and response examples; response field descriptions;
- pagination/filtering; relevant constraints; and verified client-facing errors that help users correct requests.

Do not generate exhaustive status-code tables or document unverified framework defaults, HTTP 500s, unhandled exceptions, database failures, stack traces, or internal failure causes. Reuse common authentication and error guidance instead of repeating it on every endpoint.

## Style and examples

- Use simple, concise, professional English and existing Testpress terminology.
- Prefer direct explanations. Avoid repetition, promotional language, generic advice, and unnecessary notes or warnings.
- Explain non-obvious field meanings, calculations, units, identifiers, and functional limitations; keep detail proportional to the feature.
- Use realistic fictional data, placeholder credentials/tokens, valid JSON, and internally consistent request/response examples. Keep examples reasonably sized and follow the section's existing language tabs and code conventions.

## Discrepancies

- If implementation review reveals a discrepancy, bug, security concern, or questionable behavior, report it separately in the task summary.
- Do not publish internal findings, silently substitute intended behavior for actual behavior, or modify backend behavior unless explicitly requested. Ask for clarification when the discrepancy affects documentation accuracy.

## Scope and validation

- Make only the requested documentation changes. Extend existing pages rather than creating duplicates; preserve URLs and navigation unless asked otherwise.
- Follow the repository's existing Markdown/MDX and Docusaurus conventions. Avoid unrelated formatting changes, refactoring, dependency updates, tooling, CI, or automated checks.
- For documentation changes, use the repository commands documented in `README.md`: `yarn start` for local review and `yarn build` for a production build. Check relevant links, formatting, code examples, and build output; report anything you could not validate.
