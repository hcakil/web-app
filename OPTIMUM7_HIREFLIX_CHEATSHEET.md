<a id="top"></a>

# OPTIMUM7 – VİDEO MÜLAKAT HAZIRLIĞI (HIREFLIX)
## AI Engineer / AI Automation Specialist (TR Remote)

Hazırlanma: 13 Aralık 2026, akşam güncellendi (agent ve eval bitti, repo public) · Rol: AI Engineer / AI Automation Specialist (TR Remote), 19 Kasım'da başvurulan "AI Systems Engineer (Claude-First)" ilanı

**Cevaplar İngilizce** (Optimum7 İngilizce istiyor). Açıklamalar Türkçe. Hiçbir cevabı ezberden okuma; madde işaretlerini hatırla, kendi cümlelerinle anlat.

---

<a id="known"></a>

# 1. BİLİNENLER

## Mülakat formatı (davet maili, 10 Aralık)

- Kayıtlı, tek taraflı video mülakat. Soruları sen yanıtlıyorsun, video şirkete gidiyor.
- Sessiz, iyi aydınlatılmış oda; kafe olmaz. Laptop + Chrome; telefon olmaz.
- Cevaplar İngilizce olmalı, değerlendirme buna göre yapılıyor. Uygun ve rahat kıyafet.
- 11 Aralık'ta hatırlatma geldi. Mailde son tarih yazmıyor.

**Hireflix nasıl çalışıyor:** Düşünme süresini, cevap süresini ve tekrar (retake) hakkını şirket her soru için ayrı ayarlıyor (Hireflix / Greenhouse, JazzHR). Yani kaç tekrar hakkın olduğunu ancak başladığında göreceksin. **Tek hakkın varmış gibi hazırlan.**

## Şirket

Optimum7, Miami/Coral Gables merkezli bir B2B e-ticaret büyüme ajansı. Shopify, BigCommerce ve Magento gibi platformlarla çalışıyor (Klaviyo partner sayfası). Türkiye'den remote işe alıyor, maaş USD.

## İlanın istedikleri

- Operasyonel işleri otomatikleştiren AI agent'lar ve iş akışları: veri zenginleştirme, içerik pipeline'ları, iç araçlar, müşteriye dönük özellikler
- B2B müşteriler için production'da çalışan, Claude ve OpenAI tabanlı özellikler
- Backend: REST/GraphQL, e-ticaret ve SaaS entegrasyonları, PostgreSQL/MySQL/Redis
- Production altyapısı: Docker, CI/CD, monitoring, güvenlik (OAuth 2.0, JWT, OWASP)
- **Şart:** Claude Code'u (ya da benzer bir AI kodlama aracını) her gün kullanmak; insanların gerçekten kullandığı en az bir AI sistemi geliştirmiş olmak
- **Artı:** e-ticaret platformları, MCP sunucuları, multi-agent orkestrasyon, LLM eval'ları
- **Değer verdikleri:** hızlı teslim ("prototip saatler içinde, özellik günler içinde"), sahiplik, az süreç

Aynı şirketin eski "AI Engineer" ilanı ayrıca n8n/Zapier/Make gibi otomasyon platformlarını ve Python/JavaScript bilgisini istiyordu (BuiltIn, kaldırılmış ilan).

**Senin en güçlü eşleşmelerin:** eval harness (artı olarak istedikleri "LLM evals"), her gün Claude Code + OpenSpec kullanman, canlı bir AI ürünü olan NextMatchAI, production sahipliği ve entegrasyon deneyimin.

**Zayıf noktan:** n8n/Zapier/Make deneyimin yok, e-ticaret platformlarıyla çalışmadın. Bunları dürüstçe söyle ve hemen yerine koyabileceğin şeye bağla (Q11).

---

<a id="general"></a>

# 2. GENEL TEKNİK

- Her cevap **60–90 saniye**: önce bağlam, sonra ne yaptın, sonra sonuç (rakamla). Teknik bir soruda 2 dakikayı geçme.
- Ekrana değil **kameraya** bak. Not kâğıdını kameranın hemen altına koy, sadece anahtar kelimeleri yaz.
- Bir rakam söyleyeceksen sadece aşağıdaki doğrulanmış rakamları kullan.
- İlk cümle doğrudan cevap olsun. "That's a great question" gibi girişler yapma.

<a id="numbers"></a>

## Doğrulanmış rakamların

- 9+ yıl yazılım, 6,5+ yıl production Flutter
- Rent Ready: Aralık 2022'den beri; 910 PR'ın 705'inde test (~%77,5); modernize ettiğin akış stabil hale geldikten sonra ~18 ay production incident'sız çalıştı
- Fotoğraf yükleme sorunu: 3.000+ yükleme olayını kapsayan 30 günlük telemetri
- Spam sınıflandırma hatası: 15 çalıştırmanın 7'sinde yanlış → yapılandırılmış çıktıdan sonra 15'te 0
- Eval harness: CI'da çalışıyor, uydurma kaynakta (grounding) exit code 1; evals tarafında 112 test
- Program Fit Agent (LangGraph + Gemini): 96 test, hiçbiri modeli çağırmıyor
- Agent eval: 10 sentetik aday × 3 canlı koşu → ilk öneri 30/30 doğru, yasak program 0
- Eval'in bulduğu hata: uygun program yokken agent aramayı bırakmıyor (dermatoloji 17, 8, 8 arama; bütçe 6) → "en fazla 6 arama" kontrolü her koşuda 10'da 8
- Düzeltme ve yeniden ölçüm (13 Aralık akşamı): kodda 6 çağrı limiti + "eşleşme yok" mesajı → 3 yeni koşuda 10'da 10; dermatoloji 3, 2, 2 arama; diğer kontroller değişmedi, ilk tercihler aynı kaldı. Toplam 60 koşu, 60/60 doğru ilk öneri
- Dürüst not: limitin canlıda hiç devreye girip girmediği bilinmiyor (en çok 6 çağrı görüldü); düşüşü büyük ihtimalle mesaj sağladı
- Kontrollerin kaçırdığı cümle: "It accepts J-1 visas, which fits your lack of visa needs" (vize ihtiyacı olmayan aday)
- Tek trace'li koşu: ~3,6 sn, ~6k token, ~$0.002
- NextMatchAI: Mart 2026'dan beri yayında; 63 kayıtlı kullanıcı, 1 ücretli kullanıcı (1 ay), pazarlama bütçesi yok, kullanım dönemsel; PostHog ekli
- Repo: github.com/hcakil/nextmatch-ai-lab (public, sadece sentetik veri)

---

<a id="questions"></a>

# 3. OLASI SORULAR VE CEVAP TASLAKLARI

<a id="q1"></a>

## Q1. Tell us about yourself.

**Neden soruyorlar:** İlk izlenim ve İngilizce akıcılığı.

I'm a software engineer with over nine years of experience, six and a half of them building production Flutter apps. For the last four years I've worked remotely for RentReady, a US property-services platform. I owned core workflows end to end: Flutter web and mobile, Firebase and TypeScript Cloud Functions, API contracts, and production incidents through PagerDuty.

Over the past year, AI has become the center of how I work. I use Claude Code every day with a spec-first workflow, and I build AI features myself: my own product, NextMatchAI, uses LLMs to generate research-grounded outreach drafts for medical graduates. Recently I built a Python evaluation harness that checks LLM drafts for fabricated citations, and it runs in CI.

So I'm looking for a role where I can do exactly that: ship AI systems that real users depend on. That's why this role caught my attention.

---

<a id="q2"></a>

## Q2. Why Optimum7 / why this role?

**Neden soruyorlar:** Motivasyon, şirketi araştırıp araştırmadığın.

Two reasons. First, the way you describe the work matches how I already build: Claude Code as the main interface, fast prototypes, and ownership from idea to production. Second, agency work means real client problems with measurable results. B2B eCommerce has a lot of repetitive operational work, like product data enrichment, content, and integrations between platforms, and that's exactly where AI automation creates visible value.

I also like that you list evals as a plus. Most teams skip evaluation; I think it's what separates a demo from something a client can rely on, and it's the part I've invested in most recently.

---

<a id="q3"></a>

## Q3. Walk us through your AI development workflow. How do you use Claude Code day to day?

**Neden soruyorlar:** "Claude-First" ilanın ana şartı. **En önemli soru bu.**

My workflow is spec-first. Before writing code, I describe the change in a short spec using OpenSpec: the proposal, the requirements as scenarios, a design note, and a task list. Claude Code helps me draft it, and I make the decisions. Then Claude implements task by task, in small steps, and I review each step and run the tests.

I keep a CLAUDE.md in every repo with the rules: what's in scope, what must never be committed, like keys or real user data, and the working style. Tests are my safety net. My eval harness and agent have over two hundred tests between them, none of which call a model, which lets me move fast without breaking things.

The key point for me is that AI generates and I decide. I treat Claude like a very fast teammate whose work I always review, especially around security, data handling and anything that touches production.

---

<a id="q4"></a>

## Q4. Tell us about an AI system you built that people actually use.

**Neden soruyorlar:** İlanın ikinci şartı.

NextMatchAI is a product I built for international medical graduates who apply for observerships and research positions in the US. It's a Flutter web app with TypeScript Cloud Functions on Firebase.

The core AI feature generates personalized outreach drafts to faculty. Instead of just prompting a model, the backend pulls the faculty member's publications from PubMed and builds a research-fit brief, so the draft can reference real work. Around that I added the production pieces: retries when the model is overloaded, server-side quota and subscription checks, and a contact-discovery pipeline that tries multiple providers with caching.

It's been live since March 2026. It's small: 63 people have signed up and one became a paying customer, with no marketing budget, and usage follows the application season. But they're real users with real stakes, and the product is instrumented with PostHog.

The biggest lesson was that the risky part of an LLM feature is grounding. A draft that cites a paper the professor never wrote is worse than no draft. That's why my next project was an evaluation harness to catch exactly that.

**Dikkat:** Rakamları büyütme. "Small but real" çerçevesi dürüst ve yeterli. "Active users" deme; elindeki rakam kayıtlı kullanıcı sayısı, aktif kullanıcı değil.

---

<a id="q5"></a>

## Q5. Tell us about a time an LLM produced unreliable output. How did you find and fix it?

**Neden soruyorlar:** Hata ayıklama, ölçme, sistematik düşünme. **Senin en güçlü hikayen.**

I was building an email-triage workflow with LangGraph, where a model classifies incoming emails as spam or legitimate. It looked fine in a few manual tests, but I ran the same legitimate email fifteen times and it was marked as spam seven times.

The cause wasn't the model. The code parsed the model's free-text answer with a simple string check, so a sentence like "there are no spam indicators" matched the word "spam" and triggered a false positive.

I replaced the text parsing with structured output: a Pydantic schema with an explicit boolean, a reason and a category. After the change, the same test gave zero false positives out of fifteen. I also added tracing with Langfuse, so every run shows the prompt, the output, latency and cost.

The lesson: never parse free text when you can ask for a schema, and measure over repeated runs, not one.

---

<a id="q6"></a>

## Q6. How do you test or evaluate LLM features?

**Neden soruyorlar:** İlandaki "LLM evals" artısı. **Bu artık en güçlü cevabın.**

I treat it like testing any other system: a fixed dataset, an answer key, repeated runs, and a check in CI.

In my public repo I built a tool-using agent that recommends residency programs, and an eval harness that scores it. I wrote ten synthetic candidates with traps in them: a visa no program accepts, a top-tier program that's the wrong match, a specialty with no program at all. Over three live runs, the first recommendation was right in thirty out of thirty, and it never recommended a forbidden program.

But the eval also found a real failure: when there's no matching program, the agent gives the right answer and then keeps searching, up to seventeen tool calls against a budget of six. And reading the runs found a sentence that passed every check with wrong reasoning: it told a candidate who needs no visa that a J-1 program "fits your lack of visa needs".

So I fixed it and measured again: a hard cap of six tool calls in code, plus a clearer "no match" message from the search tool. Over three new runs the budget check went from eight out of ten to ten out of ten, dermatology dropped from seventeen searches to two or three, and no other check got worse. To be honest about it: the cap probably never fired in those runs, so most of the improvement likely came from the message, and I wrote that down instead of claiming the cap did it.

The next step is a claim-level check, probably an LLM judge that I'd calibrate against examples like that visa sentence. CI replays recorded runs, so it needs no API key.

**İpucu:** Repo linkini söyle: "It's public on my GitHub, nextmatch-ai-lab."

---

<a id="q7"></a>

## Q7. A B2B eCommerce client wants to automate product data enrichment for thousands of SKUs. How would you approach it?

**Neden soruyorlar:** Senaryo sorusu, gerçek işe nasıl yaklaştığın. (Tahmin edilen soru; ilanda "data enrichment" geçiyor.)

First I'd understand the workflow and the source of truth: where product data comes from, which fields are missing, and who checks quality today. Then I'd agree on a measurable goal, for example: fill these five attributes with at least a given accuracy at a known cost per SKU.

For the build: pull the data through the platform's API, have Claude produce output against a strict schema, with structured fields and not free text, and validate every result in code. Anything below a confidence threshold or failing validation goes to a human review queue rather than straight to the store.

Before scaling, I'd label a small sample, say 50 to 100 products, and use it as an eval set, so every prompt or model change is measured. Then I'd roll out in batches, with logging, retries, rate-limit handling, and cost monitoring per run.

---

<a id="q8"></a>

## Q8. Tell us about your backend and integration experience.

**Neden soruyorlar:** İlanda REST/GraphQL, veritabanı ve entegrasyon geçiyor.

At RentReady I worked across the full stack. I designed client and backend contracts for paginated search and provider selection, where we bounded ranked results to about 12 to 15 providers per service, so the mobile app stayed responsive. The workflow I modernized synced Firebase with Microsoft Dynamics 365. I embedded Power BI into Flutter Web through a custom JavaScript web component and a Cloud Function that issued tokens scoped to each management company. I also drove a large part of our Cloud Functions migration from Gen1 to Gen2.

On the AI side, my own product integrates PubMed, several contact-enrichment providers, and a payment webhook. I'm comfortable with REST and TypeScript and Node on the backend, and I'm building my newer AI tooling in Python.

**Dürüst ol:** GraphQL'i Rent Ready'de eski sistem olarak gördün. Redis ya da PostgreSQL'i yoğun kullanmadıysan "used" deme, "familiar" de.

---

<a id="q9"></a>

## Q9. Tell us about a production incident or a reliability problem you solved.

**Neden soruyorlar:** İlandaki "production ownership".

Field technicians were losing photo uploads on poor mobile connections, which blocked their work. Instead of guessing, I looked at 30 days of telemetry covering more than 3,000 upload events and ran controlled field tests to see where failures happened.

The fix was connectivity-aware local persistence and retry: photos are saved locally first, and the upload resumes when the network stabilizes, instead of failing outright.

More broadly, I helped set up PagerDuty-based incident response from scratch: escalation policies, alert routing, on-call practices, and reducing false positives. And the core workflow I modernized ran for about 18 months without a production incident after it stabilized.

---

<a id="q10"></a>

## Q10. How do you handle the risks of LLMs in production: hallucinations, security, data privacy?

**Neden soruyorlar:** Müşteri projelerinde risk yönetimi.

For hallucinations: ground the model on real data, ask for structured output, validate in code, and measure with an eval set. For anything client-facing with high stakes, add a human review step.

For security: keys stay in environment variables and never in the repo, the model gets the least access it needs, and I treat model output as untrusted input. I validate it before it touches a database or an API, and I'm careful with prompt injection when the model reads external content.

For privacy: real customer data doesn't go into public repos or third-party tracing tools without agreement. In my own work I use synthetic data for evals and tracing for exactly that reason.

---

<a id="q11"></a>

## Q11. Have you used automation platforms like n8n, Zapier or Make?

**Neden soruyorlar:** Eski AI Engineer ilanında şart olarak geçiyordu. **Dürüst cevap ver.**

Not in production. I've mostly built automations in code, with TypeScript Cloud Functions, scheduled jobs and Python tools, because I needed tests, version control and full control over error handling.

I understand where no-code platforms shine: quick integrations between SaaS tools, and workflows that non-engineers can maintain. Their concepts map directly to what I already do: triggers, API steps, retries and webhooks. If the team standardizes on n8n or Make, I'd pick it up quickly and use code where a workflow needs custom logic or evals.

---

<a id="q12"></a>

## Q12. What's your experience with agents, multi-agent systems or MCP?

**Neden soruyorlar:** İlandaki artılar.

I built a single agent end to end in LangGraph with Gemini: it uses two tools, a program search and a publications lookup, and returns a structured answer with program ids and the sources behind each recommendation. The design choice I care about most is that the hard rules, like "the program must exist" and "the visa must fit", are checked in code after the model answers, not trusted to the prompt. Every run is traced in Langfuse, so I can see each model call, the tool calls, latency and cost.

It's measured with my own eval harness. The eval surfaced one failure mode: on a no-match it didn't know when to stop searching. I added a limit and a better tool message, re-ran it, and the budget check went from eight to ten out of ten without changing any first choice. Sixty runs in total, sixty correct first choices.

I haven't built multi-agent systems in production. MCP is my next step: exposing the agent's two tools as an MCP server so Claude or any other client can use them.

**Dikkat:** MCP sunucusunu henüz yazmadın. "Built" deme, "next step" de. Multi-agent'ı da abartma.

---

<a id="q13"></a>

## Q13. Give an example of shipping something fast.

**Neden soruyorlar:** "Prototip saatler içinde" kültürü.

The agent and its evaluation are a good example: in two days I went from a spec to a LangGraph agent with tools, then to a scored set of thirty live runs replayed in CI. Before that, the eval harness itself took about a week. In about a week, alongside other work, I went from a spec to a working tool: a spec written and validated, data models, a loader with line-numbered errors, the citation and style checks, a CLI with a clear exit-code policy, a README, and a GitHub Actions workflow. Speed came from the spec-first approach and Claude doing the implementation in small steps while I reviewed and kept the tests green.

---

<a id="q14"></a>

## Q14. How do you work remotely with a team in a different time zone?

**Neden soruyorlar:** Türkiye–ABD ekibi.

I've worked remotely with a US team for four years, so I'm used to async work: clear written updates, decisions documented in tickets or specs, and being available for overlap hours. I'm in Ankara, UTC+3, which gives a good overlap with US Eastern mornings. I was also part of the on-call rotation, so I'm comfortable being responsive when production needs it.

---

<a id="q15"></a>

## Q15. What are you currently learning or improving?

**Neden soruyorlar:** Öz farkındalık.

Python. I've used it for years for scripts, but my production work was mainly Dart and TypeScript, so I'm now building my AI tooling in Python on purpose, with Pydantic, pytest and uv, and I'm finishing the Hugging Face Agents course. And evaluation methods: moving from rule-based checks to LLM-as-judge with calibration, so the judge itself is measured.

---

<a id="q16"></a>

## Q16. Availability and anything else you'd like to add?

I'm available to start immediately and I'm set up to work as a contractor from Türkiye and invoice in USD. My agent and eval work is public on GitHub, under nextmatch-ai-lab. Thank you for the opportunity. I'd be glad to walk you through the code or do a live build session.

---

<a id="checklist"></a>

# 4. MÜLAKATTAN ÖNCE KONTROL LİSTESİ

- [ ] Kamera, mikrofon ve ışık testi (Chrome'da)
- [ ] Arka plan sade, telefon sessizde
- [ ] Q1, Q3, Q5, Q6 ve Q12'yi yüksek sesle 2'şer kez prova et (en önemlileri)
- [ ] Repo public mi, README açılıyor mu, son kez kontrol et: github.com/hcakil/nextmatch-ai-lab
- [ ] Rakam kâğıdı kameranın altında
- [ ] Laptop şarjda, internet stabil
- [ ] İlk sorudan önce düşünme süresini ve tekrar hakkını ekranda oku
