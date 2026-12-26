# Operating architecture — Genesis

This is a conceptual operating map. Direction and handoff arrows represent human-governed coordination unless a release specifically confirms code-level integration.

## Layers

| Layer | Responsibility | Evidence boundary |
| --- | --- | --- |
| Executive | Human judgment, scope, resources, promotion and acceptance | Operator-directed |
| Mission Control | Research, strategy, simulated Council review, work orders and independent review | Not an external endorsement |
| Commercial execution | TERMINUS; research, documents, prospecting, proposals, applications and receipts | Private records excluded; sanitized method in [CareerForge workflow](workflows/COMMERCIAL-EXECUTION.md) |
| Engineering execution | Codex; implement, debug, test and publish authorized technical changes | Per-project release and BLACKBOX receipts |
| Reusable intelligence | CognitionForge; validated model proposals, procedures, deterministic computation and bounded knowledge | Release-level qualification |
| Presentation | BARROS Surface; shared navigation, theme and approval patterns | UI reuse is not shared data or permission |
| Applications | RealtyForge, ClaimsForge, Lex4I, Fieldnote, VoiceForge, MicroForge, spatial projects and more | [Portfolio](PORTFOLIO.json) specifies scope |
| Evaluation and continuity | Engineering Intervention Ledger, BLACKBOX, recovery, GitHub, versioned skills and handoffs | Evidence establishes specific results, not global certification |

## Architectural principles

- Agent execution follows a human-authorized work order; no simulated Council or historical document grants new authority.
- Keep application data, logic and permissions distinct from presentation and model inference.
- Prefer deterministic evaluation for calculable rules; treat model proposals as untrusted until validated.
- Maintain source references, visible uncertainty and explicit review/approval gates. Separate a proposed action from its actual effect and receipt.
- Reuse only where interfaces, permissions and tests demonstrate portability. Public source access does not confer a license.
- Preserve original records privately; publish sanitized evidence with explicit limitations.
- Evaluate mobile, browser and native deployment separately. Resource profiles, actual device acceptance and concurrency measurements must retain their test conditions.

## Current state

The public portfolio includes working synthetic evaluation applications, independently published technical receipts, local native workstations and research-only repositories. Some architecture links reflect operating practice rather than code-level integration. The Genesis repository is documentary; no executable operating system or new application migration has been implemented here.
