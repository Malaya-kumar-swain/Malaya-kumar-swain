<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Malaya Kumar Swain, Senior Technical Manager (AI), Bengaluru: AI Technology Leader · Agentic & Voice AI · Responsible AI" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/malayakumarswain"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-malayakumarswain-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://malayakumarswain.com"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-malayakumarswain.com-111827?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Location" src="https://img.shields.io/badge/Based_in-Bengaluru,_India-FF9933?style=flat-square">
</p>

**Malaya Kumar Swain** is a Senior Technical Manager (AI) at Jio Platforms in Bengaluru, India. He leads agentic, voice-first AI built for 400M+ users across 12+ Indian languages, and he is the author of five open-source Responsible AI tools on PyPI. Website: [malayakumarswain.com](https://malayakumarswain.com) · LinkedIn: [linkedin.com/in/malayakumarswain](https://www.linkedin.com/in/malayakumarswain)

### I make frontier AI dependable.

Frontier capability is easy to demo and hard to trust. For 21 years I have built the platforms that sit between powerful technology and the people who depend on it: first in banking data and regulation at ANZ, Commonwealth Bank and HSBC, then in GenAI platforms, and now in **agentic, voice-first consumer AI built for 400M+ people across 12+ Indian languages** at Jio Platforms.

I lead the whole system: architecture, product, delivery, security and the teams that build it.

---

### How I lead

| Principle | In practice |
|:--|:--|
| **Trust is architecture, not a feature** | Guardrails, privacy and human-in-the-loop governance are designed in from layer one, never bolted on after launch. |
| **Latency is a product decision** | A useful signal in two seconds on a 2G phone beats a perfect answer nobody waits for. |
| **Scale is a team sport** | The hardest system to align is the org chart. I have led 100+ people across vendors, time zones and three continents. |

---

### Selected impact

| Platform | Mandate | Outcome |
|:--|:--|:--|
| **Consumer agentic AI** · Jio Platforms · *2026–now* | Voice-first AI assistant for India: multi-agent orchestration, agentic RAG, MCP tools, real-time voice, Responsible AI and DPDP compliance | Built for **400M+ users** in **12+ languages**; leading a **17-member** cross-platform team |
| **GenAI master data** · Fortune 500 manufacturer · *2023–26* | Replace legacy MDM with a GenAI platform on AWS (LLM onboarding, RAG, MCP, guardrails, Spark) | **$1.5M+/yr** saved · **50M+ records, zero loss** · source onboarding **6+ weeks → 5 days** |
| **Regulatory data** · Commonwealth Bank · *2022–23* | Move APRA reporting from SQL to Spark on a governed Snowflake platform | Nightly batch **4 h → 28 min** · late regulatory submissions **−30%** |
| **Cloud data estate** · ANZ Bank · *2013–22* | Teradata → BigQuery migration with a 100+ person, five-vendor ecosystem | Query scan volume **−90%** · analyst queries **45 s → <3 s** · manual effort **−60%** |

---

### Building in the open

<table>
<tr>
<td width="50%" valign="top">

#### [Vismriti](https://github.com/Malaya-kumar-swain/vismriti)
**Consent, purpose limitation and right-to-erasure for RAG and AI agents, built for India's DPDP Act.**

Purpose-bound retrieval · erasure that propagates across vector stores, caches, agent memory and logs · signed deletion certificates · Indian PII masking · MCP server.

`Python` `RAG` `MCP` `Privacy engineering`

</td>
<td width="50%" valign="top">

#### [Kavach-Eval](https://github.com/Malaya-kumar-swain/kavach-eval)
**Red-team your AI assistant in the languages India actually speaks.**

Prompt-injection and data-leak probes in Hindi, Hinglish, Odia and Tamil · zero-width and look-alike obfuscation · indirect injection through RAG documents · judge-free scoring · a CI gate that blocks a release when any language leaks.

`Python` `AI security` `Red-teaming` `Indic languages`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [Agent-Pariksha](https://github.com/Malaya-kumar-swain/agent-pariksha)
**Find out what your AI agent does when its tools fail.**

Fault injection and safety checks for agents that take actions: lost responses that cause double payments, malformed data, hidden instructions, and a CI gate on reliability.

`Python` `AI agents` `Reliability` `Testing`

</td>
<td width="50%" valign="top">

#### [Nakli-Data](https://github.com/Malaya-kumar-swain/nakli-data)
**Safe fake Indian personal data, labelled for testing privacy tools.**

Aadhaar, PAN, GSTIN and UPI values that pass real checksums, inside realistic messages in English, Hindi, Hinglish and Odia, written the tricky ways real users write them · a scorer for any PII detector, benchmarked on Presidio and Vismriti.

`Python` `Synthetic data` `PII` `DPDP`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [AI-Kavach-Pack](https://github.com/Malaya-kumar-swain/ai-kavach-pack)
**Describe an AI system once. Get its governance pack in one command.**

Risk tier, system card, DPDP checklist with section numbers, vendor questions, pre-launch checklist, incident plan and board summary · a gap check that can block a release in CI.

`Python` `AI governance` `DPDP` `Risk`

</td>
<td width="50%" valign="top">

#### [AI Governance Playbook](https://github.com/Malaya-kumar-swain/ai-governance-playbook)
**Practical templates for taking GenAI and AI agents from idea to production safely in Indian enterprises.**

Use-case intake · risk tiering · approval matrix · pre-launch checklist · DPDP for AI · vendor due diligence · incident response · board reporting.

`Templates` `AI governance` `Responsible AI`

</td>
</tr>
</table>

<sub>All five tools are on PyPI: `pip install vismriti kavach-eval agent-pariksha nakli-data ai-kavach-pack`</sub>

### Upstream contributions

- **Microsoft Presidio** (privacy library, 6M+ downloads a month): reported that its Aadhaar and PAN recognisers miss numbers written in Indian-script digits ([presidio#2481](https://github.com/data-privacy-stack/presidio/issues/2481)).
- **NVIDIA garak** (LLM vulnerability scanner): proposed Indian-language prompt-injection probes, with results from Kavach-Eval ([garak#2456](https://github.com/NVIDIA/garak/issues/2456)).
- **Faker** (test-data library): reviewed the fix for invalid Aadhaar check digits in the `en_IN` provider, merged in Dec 2026 ([faker#2526](https://github.com/joke2k/faker/pull/2526)).

<sub>**Next:** Bharat Voice Eval, an open bench for Indian-language voice agents under code-mixed speech, 2G/3G latency and noisy audio.</sub>

---

### Writing

- [One Hindi sentence broke an AI assistant's only rule: a five-language red-team test](https://www.linkedin.com/feed/update/urn:li:activity:7526670207994544128/)
- [A privacy filter only protects the languages you tested it in](https://www.linkedin.com/feed/update/urn:li:activity:7529198998428012545/)
- [AI agents need their own ID](https://www.linkedin.com/feed/update/urn:li:activity:7527012749361606656/)
- [Enterprise AI doesn't die in the lab. It dies in the approval chain.](https://www.linkedin.com/feed/update/urn:li:activity:7483038945430134784/)
- [Most agentic AI being built right now will quietly fail in production](https://www.linkedin.com/feed/update/urn:li:activity:7478101701955174400/)
- [We cut a data platform bill by 90 percent. The hardest part was not the technology.](https://www.linkedin.com/feed/update/urn:li:activity:7478456922912972800/)
- [Everyone is building AI for the richest 100 million people. I build it for the next billion.](https://www.linkedin.com/feed/update/urn:li:activity:7476016748702490624/)

More on [LinkedIn](https://www.linkedin.com/in/malayakumarswain/recent-activity/all/).

---

### Where I go deep

**Agentic AI:** multi-agent orchestration (Google ADK), MCP, agentic RAG, LLM gateways and model routing<br>
**Voice AI:** real-time pipelines (LiveKit, WebRTC), multilingual and code-mixed speech, low-bandwidth UX<br>
**Responsible AI:** guardrails, prompt-injection defence, privacy by design, DPDP compliance, evaluation<br>
**Data and cloud:** AWS (Bedrock, EMR), GCP (BigQuery), Spark, Snowflake, OpenSearch, Qdrant<br>
**Delivery:** product strategy, SAFe portfolio planning, multi-vendor programmes, PMP

---

<sub>Career: Jio Platforms · Apptad · Commonwealth Bank of Australia · ANZ Bank · Accenture (Target) · IBM (Walmart) · HSBC · Effigent<br>
Credentials: PMP · SAFe 6.0 POPM · B.E. Information Technology<br>
Views and code here are my own.</sub>
