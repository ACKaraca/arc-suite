# ADR-0022: Two assistance layers, open and member service

Every Arc application ships an open assistance layer that is complete with the user's own model
access, and can connect to an optional member service, operated outside the repositories, through a
published contract that keeps documents, tools, checks and approval on the user's machine.

- **Status:** Proposed
- **Scope:** Suite
- **Relationship:** Extends [ADR-0014](0014-assistance-is-optional-and-provider-neutral.md) and
  [ADR-0019](0019-assistance-levels-grounding-and-deterministic-checking.md); changes none of their
  decisions.
- **Approval:** The two layers are the maintainer's decision of 2026-12-27. The service contract
  affects every repository, so this record becomes Accepted when the [RFC](../rfcs/README.md) on it
  is accepted.

## Context

[ADR-0014](0014-assistance-is-optional-and-provider-neutral.md) lets the user choose any provider and
keeps hosted assistant services outside the repositories. It does not say how an application talks to
such a service, what the service may ask of the application, or what the open application must be able
to do without it. Without those rules a service could become a condition for useful assistance, or a
second path to the document with weaker checks than the first.

## Decision

- **Open layer.** The assistant host, panel, provider adapters, instructions, tool definitions and
  task suites are in the open repositories and in every release build. The user brings the model: a
  local runtime, an API key at a compatible provider, an organization endpoint, or an assistant
  program connected over the Model Context Protocol. Every assistance capability in a product's
  capability files is offered in this layer when its task suite passes.
- **Member service.** A service with its own agents, instructions and server-side tools may be
  operated for members. Its code, instructions, agent definitions and operating data are not in the
  open repositories and not in any release build.
- **One contract.** Applications reach the service only through a published, versioned assistance
  service contract. The client side of the contract is open source, any operator can implement the
  server side, and the address is a setting.
- **Same enforcement.** Tools that read or change a document run in the application, under the same
  levels, scope, data envelope, checkers, preview and approval as in the open layer. The service
  never receives write access to a document and cannot relax a rule of the host.
- **No dependence.** Without the service, or after a membership ends, the open layer and every
  document work unchanged. No capability is removed from the open layer or limited in it to favor
  the service.
- **No contact before sign-in.** An application sends nothing to the service before the user signs
  in to it, and nothing of a document before the user approves it for that project.

## Consequences

- `arc-core` owns the client side of the contract beside the existing provider adapters; products add
  no service-specific code.
- The rules of [assistance](../architecture/assistance.md) apply to both layers, and the same task
  suites measure both.
- Data that a user sends to the member service is held by its operator, so the panel shows the
  operator, the retention terms and where the data is processed before the first request.
- Server-side tools can offer content and computation, such as planning or rule data, but their
  results reach a document only as a proposal that the product's own checkers examine.
- The contract is a public interface: changes follow its version rules, and it needs fixtures and a
  test server in the open repositories.

## Alternatives considered

- **A closed assistant component inside the release builds.** The published builds would no longer
  be what the open repositories produce, and users could not inspect the part that handles their
  documents.
- **A separate closed program connected over the Model Context Protocol.** Keeps the boundary, but
  the user installs and updates a second program and loses the panel's proposal review, partial
  acceptance and send preview. It remains possible for any assistant program.
- **The service as one more chat-completions endpoint.** Needs no new contract, but the
  conversation loop then runs in the application, so server-side agents, tools and long tasks are
  not available.
- **Only the open layer.** Leaves users without model access of their own with no assistance.

## Trigger to reopen

The contract cannot carry a documented assisted workflow, or a rule of the host has to be relaxed
for the service to work.
