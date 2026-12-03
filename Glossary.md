# Glossary

| Term | Meaning |
|---|---|
| **AX tree** | Accessibility tree: semantic role/name/state tree computed from the flat DOM tree; a compact, shadow-DOM-aware observation for agents. |
| **BiDi (WebDriver BiDi)** | W3C bidirectional browser-automation protocol over WebSocket. |
| **Blink / WebKit / Gecko / Servo / Ladybird** | Browser engines — see [Existing Browser Engines](Existing-Browser-Engines). |
| **Boa** | Rust ECMAScript engine; used by Kitesurf for `eval` inside isolates. |
| **CDP** | Chrome DevTools Protocol; JSON over WebSocket with domains (`Page`, `DOM`, `Runtime`, `Target`…). |
| **Compositor / Viz** | Chromium's layer assembly and GPU/display process. |
| **Context (browser context)** | An isolated profile (cookies, storage) inside one browser; cheaper than a new browser. |
| **CUA** | Computer-Using Agent: model operating GUIs from screenshots with mouse/keyboard actions. |
| **DOM** | Document Object Model: node tree and APIs for a page. |
| **Fail-closed** | Deny by default when policy cannot be evaluated (e.g., Browserr networking). |
| **Flat tree** | The composed tree of light DOM plus shadow trees and slots, used for rendering/AX. |
| **Headless shell** | Separate minimal Chromium binary for non-headed use. |
| **Isolate (V8)** | An independent JavaScript heap/VM instance; Workers run one per request context. |
| **JA3 / JA4** | TLS client fingerprints (JA4 sorts fields to stay stable under extension randomisation). |
| **Layout on demand** | Computing geometry only when requested (Moli). |
| **MCP** | Model Context Protocol: tool interface for LLM clients (stdio/HTTP). |
| **OOPIF** | Out-of-process iframe (cross-site frames in separate processes). |
| **PSS** | Proportional Set Size: memory with shared pages divided among mappers; sums fairly across process trees. |
| **Prompt injection (indirect)** | Instructions hidden in untrusted content that an LLM follows. |
| **RenderingNG** | Chromium's 12-stage rendering architecture. |
| **Settle / idle** | The point at which a page is considered finished loading and mutating. |
| **Set-of-Mark (SoM)** | Numbered visual marks on screenshots enabling referential grounding. |
| **Shadow DOM** | Encapsulated DOM subtree attached to a host element. |
| **Site Isolation** | Process separation per site in Chromium/Firefox. |
| **SSRF** | Server-side request forgery: tricking a fetcher into contacting internal addresses. |
| **Stylo** | Servo's parallel CSS engine (also in Firefox, Moli, Kitesurf). |
| **Target (CDP)** | A debuggable entity (page, worker, iframe) with a `targetId`. |
| **TLS fingerprint** | Identity inferred from ClientHello parameters. |
| **V8 / SpiderMonkey / JavaScriptCore** | JavaScript engines of Chrome/Node, Firefox/Servo, Safari/WebKit. |
| **Wilson interval** | Confidence interval for a binomial proportion with good small-sample behaviour. |
| **WebMCP** | Proposal for pages to expose callable tools to agents. |
| **WPT** | Web Platform Tests: cross-browser conformance suite. |
