# References

All links were live when the wiki was compiled (Dec 2026). Vendor documents describe the projects' own claims; where we measured something ourselves the chapter says so.

## A. Browser engines — architecture and history
1. Chrome for Developers — *RenderingNG architecture* — <https://developer.chrome.com/docs/chromium/renderingng-architecture>
2. Mariko Kosaka — *Inside look at modern web browser* (parts [1](https://developer.chrome.com/blog/inside-browser-part1), [2](https://developer.chrome.com/blog/inside-browser-part2), [3](https://developer.chrome.com/blog/inside-browser-part3), [4](https://developer.chrome.com/blog/inside-browser-part4))
3. Reis, Moshchuk, Oskov — *Site Isolation: Process Separation for Web Sites within the Browser*, USENIX Security 2019 — <https://www.usenix.org/conference/usenixsecurity19/presentation/reis>
4. V8 — *Launching Ignition and TurboFan* — <https://v8.dev/blog/launching-ignition-and-turbofan>
5. WebKit — *Speculation in JavaScriptCore* — <https://webkit.org/blog/10308/speculation-in-javascriptcore/>
6. Mozilla Hacks — *Quantum CSS (Stylo)* — <https://hacks.mozilla.org/2017/08/inside-a-super-fast-css-engine-quantum-css-aka-stylo/> · *WebRender* — <https://hacks.mozilla.org/2017/10/the-whole-web-at-maximum-fps-how-webrender-gets-rid-of-jank/> · *Fission* — <https://hacks.mozilla.org/2021/05/introducing-firefox-new-site-isolation-security-architecture/>
7. Servo — <https://servo.org/> · Ladybird — <https://github.com/LadybirdBrowser/ladybird> · Ladybird talk at W3C — <https://www.w3.org/events/meetings/8e1ca708-fdbf-4264-a79b-4c953fa85248>
8. Microsoft — *Making the web better through more open source collaboration* (Edge → Chromium) — <https://blogs.windows.com/windowsexperience/2018/12/06/microsoft-edge-making-the-web-better-through-more-open-source-collaboration/>
9. Chromium — design documents — <https://www.chromium.org/developers/design-documents/> · get the code — <https://www.chromium.org/developers/how-tos/get-the-code/> · Chrome headless shell — <https://developer.chrome.com/blog/chrome-headless-shell> · CEF — <https://bitbucket.org/chromiumembedded/cef>
10. Wikipedia — [WebKit](https://en.wikipedia.org/wiki/WebKit) · [Blink](https://en.wikipedia.org/wiki/Blink_(browser_engine)) · [Little's law](https://en.wikipedia.org/wiki/Little%27s_law) · [Amdahl's law](https://en.wikipedia.org/wiki/Amdahl%27s_law) · [Wilson score interval](https://en.wikipedia.org/wiki/Binomial_proportion_confidence_interval#Wilson_score_interval)

## B. Standards and specifications
11. WHATWG [HTML](https://html.spec.whatwg.org/) · [DOM](https://dom.spec.whatwg.org/) · [Fetch](https://fetch.spec.whatwg.org/)
12. W3C [CSS 2.2 visual details](https://www.w3.org/TR/CSS22/visudet.html) · [WebDriver](https://www.w3.org/TR/webdriver2/) · [WebDriver BiDi](https://w3c.github.io/webdriver-bidi/)
13. [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/) · [Model Context Protocol](https://modelcontextprotocol.io/specification) · [WebMCP](https://webmachinelearning.github.io/webmcp/) ([repo](https://github.com/webmachinelearning/webmcp))
14. [RFC 9421 — HTTP Message Signatures](https://www.rfc-editor.org/rfc/rfc9421) · [Web Platform Tests](https://wpt.fyi) ([docs](https://web-platform-tests.org/running-tests/)) · [UA Client Hints](https://developer.chrome.com/docs/privacy-sandbox/user-agent/)
15. Linux kernel — `/proc` and PSS — <https://www.kernel.org/doc/html/latest/filesystems/proc.html>

## C. AI-native browser engines and tools
16. Lightpanda — <https://github.com/lightpanda-io/browser> · <https://lightpanda.io>
17. Obscura — <https://github.com/h4ckf0r0day/obscura>
18. Moli (Lexmount) — <https://github.com/lexmount/moli>
19. Cloudflare — *Introducing Kitesurf* — <https://blog.cloudflare.com/kitesurf> · [docs](https://developers.cloudflare.com/browser-run/kitesurf/) · [open-source changelog](https://developers.cloudflare.com/changelog/post/2026-11-12-kitesurf-open-source/) · [repo](https://github.com/cloudflare/kitesurf)
20. Navette — <https://github.com/slabbdev/navette> · [write-up](https://dev.to/slabb/594-kb-to-orbit-a-browser-for-ai-agents-with-no-chromium-attached-1odg)
21. servo-fetch — <https://docs.rs/crate/servo-fetch-cli/latest> · servo-agent — <https://pypi.org/project/servo-agent/> · Browserr — <https://pypi.org/project/browserr-mcp/>
22. Components: [html5ever](https://github.com/servo/html5ever) · [Stylo](https://github.com/servo/stylo) · [Blitz](https://github.com/DioxusLabs/blitz) · [Taffy](https://github.com/DioxusLabs/taffy) · [Vello](https://github.com/linebender/vello) · [Boa](https://github.com/boa-dev/boa) · [rusty_v8](https://github.com/denoland/rusty_v8) · [deno_core](https://github.com/denoland/deno_core) · [jsdom](https://github.com/jsdom/jsdom) · [parse5](https://github.com/inikulin/parse5)
23. Automation: [Playwright](https://playwright.dev) · [Puppeteer](https://pptr.dev) · [chromedp](https://github.com/chromedp/chromedp) · [Playwright MCP](https://github.com/microsoft/playwright-mcp) · [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)
24. Frameworks: [Browser Use](https://github.com/browser-use/browser-use) · [Stagehand](https://github.com/browserbase/stagehand) · [Steel](https://github.com/steel-dev/steel-browser) · [Browserless](https://github.com/browserless/browserless) · [Firecrawl](https://github.com/firecrawl/firecrawl) · [Jina Reader](https://github.com/jina-ai/reader)
25. Identity-focused variants: [Camoufox](https://github.com/daijro/camoufox) · [Patchright](https://github.com/Kaliiiiiiiiii-Vinyzu/patchright) · [nodriver](https://github.com/ultrafunkamsterdam/nodriver) · Verso — <https://github.com/versotile-org/verso>

## D. Research literature
26. Shi et al. — *World of Bits* (ICML 2017) — <http://proceedings.mlr.press/v70/shi17a.html>
27. Nakano et al. — *WebGPT* — <https://arxiv.org/abs/2112.09332>
28. Yao et al. — *WebShop* — <https://arxiv.org/abs/2207.01206> · *ReAct* — <https://arxiv.org/abs/2210.03629>
29. Deng et al. — *Mind2Web* — <https://arxiv.org/abs/2306.06070>
30. Zhou et al. — *WebArena* — <https://arxiv.org/abs/2307.13854> · Koh et al. — *VisualWebArena* — <https://arxiv.org/abs/2401.13649>
31. He et al. — *WebVoyager* — <https://arxiv.org/abs/2401.13919> · Zheng et al. — *SeeAct* — <https://arxiv.org/abs/2401.01614> · Lù et al. — *WebLINX* — <https://arxiv.org/abs/2402.05930>
32. Xie et al. — *OSWorld* — <https://arxiv.org/abs/2404.07972> · Chezelles et al. — *BrowserGym* — <https://arxiv.org/abs/2412.05467> · *Online-Mind2Web* — <https://arxiv.org/abs/2504.01382> · OpenAI — *BrowseComp* — <https://openai.com/index/browsecomp/>
33. Gur et al. — *WebAgent* — <https://arxiv.org/abs/2307.12856> · Abuelsaad et al. — *Agent-E* — <https://arxiv.org/abs/2407.13032> · Yang et al. — *AgentOccam* — <https://arxiv.org/abs/2410.13825> · Song et al. — *Beyond Browsing* — <https://arxiv.org/abs/2410.16464> · Yang et al. — *Set-of-Mark* — <https://arxiv.org/abs/2310.11441>

## E. Security and identity
34. Greshake et al. — *Not what you've signed up for* — <https://arxiv.org/abs/2302.12173> · OWASP LLM01 — <https://genai.owasp.org/llmrisk/llm01-prompt-injection/> · OWASP SSRF — <https://owasp.org/www-community/attacks/Server_Side_Request_Forgery>
35. Debenedetti et al. — *AgentDojo* — <https://arxiv.org/abs/2406.13352> · Zhan et al. — *InjecAgent* — <https://arxiv.org/abs/2403.02691> · Hines et al. — *Spotlighting* — <https://arxiv.org/abs/2403.14720> · Debenedetti et al. — *CaMeL* — <https://arxiv.org/abs/2503.18813>
36. Brave — [Comet prompt injection](https://brave.com/blog/comet-prompt-injection/) · [Unseeable prompt injections](https://brave.com/blog/unseeable-prompt-injections/)
37. JA3 — <https://github.com/salesforce/ja3> · JA4 — <https://github.com/FoxIO-LLC/ja4> · Shuster — *Passive fingerprinting of HTTP/2 clients* — <https://www.blackhat.com/docs/eu-17/materials/eu-17-Shuster-Passive-Fingerprinting-Of-HTTP2-Clients-wp.pdf> · [tls.peet.ws](https://tls.peet.ws) · [bot.sannysoft.com](https://bot.sannysoft.com) · [CreepJS](https://github.com/abrahamjuliot/creepjs)
38. Cloudflare — [Turnstile](https://developers.cloudflare.com/turnstile/) ([testing keys](https://developers.cloudflare.com/turnstile/troubleshooting/testing/)) · [Bots](https://developers.cloudflare.com/bots/) · hCaptcha — [test keys](https://docs.hcaptcha.com/#integration-testing-test-keys)

## F. Industry sources
39. OpenAI — [Operator](https://openai.com/index/introducing-operator/) · [Computer-Using Agent](https://openai.com/index/computer-using-agent/) · TechCrunch — [Atlas](https://techcrunch.com/2025/10/21/openai-launches-an-ai-powered-browser-chatgpt-atlas/)
40. Anthropic — [Computer use](https://www.anthropic.com/news/3-5-models-and-computer-use) · [Claude in Chrome](https://claude.com/resources/articles/claude-for-chrome)
41. Fortune — [AI browser wars](https://fortune.com/2025/10/11/ai-browser-wars-agents-google-perplexity-opera-comet-neon-gemini)
42. Browserbase — [customer stories](https://www.browserbase.com/customer-stories) · The New Stack — [headless browsers for AI agents](https://thenewstack.io/why-headless-browsers-are-a-key-technology-for-ai-agents/)

## G. Infrastructure
43. GitHub Actions — [hosted runners](https://docs.github.com/en/actions/using-github-hosted-runners/using-github-hosted-runners/about-github-hosted-runners) · [matrix jobs](https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs)
44. Perfetto — <https://perfetto.dev/>
