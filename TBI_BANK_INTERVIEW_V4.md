<a id="top"></a>

# TBI BANK – BANKING APP TECHNICAL LEAD
## Interview Cheat Sheet – Version 4

---

# PART 1 – INTRODUCTION & MOTIVATION

<a id="q1"></a>

## Q1. Tell me about yourself.

**90-second answer**

Sure. I'm Hazim, and I have around nine and a half years of software engineering experience, including more than six years working with Flutter and Dart in production.

I started my career working across different software development areas, but over the years, I specialized in mobile engineering.

At Labor Bilişim, I worked as a Mobile Team Lead, managing a team of three, including myself, with two direct reports. I was responsible for sprint planning, task allocation, prioritization, progress tracking, and technical decisions. I also participated in recruitment and mentored developers.

More recently, at Rent Ready, a US-based company, I took on significant technical leadership responsibilities. I was one of three key people involved in architectural and technical decision-making.

My experience includes Flutter mobile and web development, API integrations, data consistency, production reliability, and mobile architecture.

I particularly enjoy solving complex engineering problems and taking ownership beyond just implementing features. I'm now looking for an opportunity where I can combine hands-on engineering with technical leadership and team development.

**Remember:** Experience → Labor Bilişim → Rent Ready → Technical expertise → Motivation.

---

<a id="q2"></a>

## Q2. Why are you interested in joining tbi bank?

What attracted me to tbi bank is its digital approach to financial services.

I noticed that the company is building more than a traditional banking application. It brings together daily banking, payments, credit, savings, and shopping in one digital ecosystem.

I find that interesting because it creates real engineering challenges around reliability, integrations, data consistency, and user experience.

I also noticed that tbi bank has invested in a technology hub in Türkiye, which makes the opportunity particularly interesting to me.

Regarding the role, what I like most is the combination of technical ownership, team leadership, and end-to-end product delivery.

At Labor Bilişim, I had direct team management responsibilities, and at Rent Ready, I was deeply involved in architectural decisions and production engineering.

I'm now looking for an opportunity where I can combine hands-on engineering with technical leadership and team development.

That's why I believe this role is an interesting next step for me.

**Remember:** Digital banking → Product ecosystem → Türkiye technology hub → Leadership + engineering.

---

<a id="q3"></a>

## Q3. Why are you leaving Rent Ready?

My decision to explore new opportunities is mainly related to an organizational change rather than my performance or motivation.

Rent Ready made a strategic decision to wind down its offshore team. I was one of the team members retained during the transition period.

I've had a very good experience there, worked with a talented team, and gained valuable experience in production engineering and technical ownership.

Now I'm looking for my next opportunity, where I can continue contributing technically while taking on broader leadership responsibilities.

That's also why this position caught my attention.

**Remember:** Organizational change → Retained during transition → Positive experience → Next opportunity.

---

# PART 2 – TECHNICAL LEADERSHIP

<a id="q4"></a>

## Q4. Tell me about a major technical decision you made.

**Rent Ready – Architectural migration**

One significant example was a major architectural migration at Rent Ready.

We had an existing V1 architecture based on Redux, GraphQL, and a TypeScript API repository. Over time, the GraphQL implementation had become quite complex, and introducing new features was taking too much time.

We moved towards a new V2 architecture using GetX and Firebase, while keeping the existing system running during the transition.

I was one of the key people involved in technical decision-making and contributed to most of the features across both versions.

On the data side, Dataverse was our source of truth, while the backend team handled synchronization between Dataverse, Cosmos DB, and Firestore.

One of the main challenges was maintaining consistency and compatibility while both versions were in use.

This experience taught me that architectural migrations require careful planning, coordination between teams, and a strong understanding of data ownership.

**Follow-up: Why didn't you replace the old architecture immediately?**

Because the existing application was already running in production. A gradual migration allowed us to introduce the new architecture without disrupting the existing application.

**Keywords:**
- Legacy architecture
- GraphQL complexity
- Redux / TypeScript
- GetX / Firebase
- V1 and V2 coexistence
- Dataverse as source of truth
- Data synchronization
- Migration strategy

**Important:** Do not claim that you implemented a V1/V2 feature toggle.

---

<a id="q5"></a>

## Q5. Tell me about a production incident you handled.

**Rent Ready – PagerDuty / API rollback**

At Rent Ready, I was part of the production on-call rotation using PagerDuty.

During one of my on-call shifts, we encountered a production issue related to API and mobile application compatibility.

The API had been deployed before the corresponding mobile application changes were available. Existing mobile applications were still depending on the previous API contract.

Since we couldn't immediately release an updated mobile application to all users, we had to roll back the API to restore compatibility.

I was on call and involved in handling the incident.

The important lesson was that API changes must remain backward compatible with mobile application versions already in production.

This reinforced the importance of deployment coordination, backward compatibility, and having a clear rollback strategy.

**Follow-up: What would you do differently to prevent this issue?**

I would put stronger emphasis on backward-compatible API changes, deployment sequencing, and integration testing against previously released mobile application versions.

**Keywords:**
- PagerDuty
- On-call responsibility
- API compatibility
- Mobile clients
- API rollback
- Backward compatibility
- Deployment strategy

---

<a id="q6"></a>

## Q6. How do you handle disagreements within your team?

**Example – Third-party messaging SDK evaluation**

I think technical disagreements are quite normal in software development, especially when different stakeholders have different expectations.

My approach is to make decisions based on evidence rather than personal preferences.

For example, at Rent Ready, we had a requirement to introduce a messaging feature to reduce customer support phone calls and operational costs.

Building the feature from scratch would have required significant development effort.

Instead, we created a dedicated research task. One engineer evaluated third-party SDK options, prepared a small demo, and documented the findings.

We reviewed the solution against customer requirements and the QC team's expectations. We also tested the demo ourselves and discussed potential issues before making a decision.

We eventually integrated a third-party SDK and used telemetry to understand actual user adoption. The initial implementation took about one sprint.

However, the data showed that many customers still preferred calling customer support instead of using messaging.

For me, this was a valuable lesson: technical decisions should consider not only implementation effort but also actual user behavior and business outcomes.

**Follow-up: What did you learn from this experience?**

I learned that we shouldn't assume users will change their behavior just because we introduce a new feature. It's important to validate assumptions through real usage data before investing heavily in custom development.

**Keywords:**
- Technical research
- Dedicated tech story
- Third-party SDK
- Proof of concept
- Stakeholder expectations
- Telemetry
- User adoption
- Business value

---

<a id="leadership"></a>

# PART 3 – LEADERSHIP EXPERIENCE

## Labor Bilişim

- Mobile Team Lead.
- Three-person mobile team, including myself.
- Two direct reports.
- Sprint planning and prioritization.
- Task allocation and progress tracking.
- Technical client meetings.
- Recruitment involvement for backend and game development roles.
- Mentoring and training developers.
- Technical decisions, with escalation to CEO/General Manager when needed.

## Rent Ready

- One of three key technical decision-makers.
- Architectural discussions and technical direction.
- Contribution to V1/V2 migration.
- Development across both versions.
- API contracts and data consistency.
- PagerDuty production on-call responsibility.
- Production reliability.

---

# PART 4 – BANKING EXPERIENCE GAP

<a id="q7"></a>

## Q7. You haven't worked in banking before. Why should we consider you?

That's correct. I haven't worked directly in banking or fintech before.

However, many of the engineering challenges that are critical in banking applications are familiar to me, such as data consistency, API reliability, race conditions, backward compatibility, and production stability.

At Rent Ready, I dealt with complex synchronization problems, architectural migrations, and production incidents.

Before that, at Labor Bilişim, I managed a mobile development team with two direct reports and was responsible for technical decisions, recruitment, and project delivery.

So while banking would be a new domain for me, mobile engineering, technical leadership, and team management are not.

I understand that banking has specific security and regulatory requirements, and I'm prepared to learn those.

**Important sentence:**

"Banking would be a new domain for me, but mobile engineering, technical leadership, and team management are not."

<a id="q8"></a>

## Q8. How would you compensate for your lack of banking experience?

I would start by understanding the existing architecture, business flows, security requirements, and regulatory constraints.

I wouldn't assume that all financial transactions work like ordinary API operations.

I would work closely with backend, security, compliance, and product teams to understand the critical requirements.

My existing experience with API contracts, asynchronous operations, data consistency, and production reliability would give me a strong engineering foundation to build on.

---

<a id="questions"></a>

# PART 5 – QUESTIONS FOR TINA

1. How is the mobile engineering team currently structured?
2. How much of this position is hands-on technical leadership versus people management?
3. What are the main technical challenges the team is currently facing?
4. Is the mobile application primarily Flutter, native iOS/Android, or a combination?
5. What would success look like in the first six months?

### Additional practical questions

- Is this position based within the Turkish technology organization or the international engineering organization?
- What employment arrangements are available for someone working from Ankara, Türkiye?
- What are the next steps in the interview process?

---

<a id="verify"></a>

# PART 6 – IMPORTANT FACTS TO VERIFY

- Exact duration of Team Lead responsibility at Labor Bilişim.
- Formal performance evaluation responsibilities.
- Exact resolution and timeline of the PagerDuty incident.
- Specific technical details of the V1/V2 migration.
- Exact final working date at Rent Ready.
- Türkiye employment, B2B or EOR arrangements.
- Salary expectations.

---

<a id="positioning"></a>

# CORE POSITIONING

Hands-on Technical Lead with previous direct people management experience, strong Flutter engineering expertise, and production ownership.

**My career direction:**

Combining hands-on engineering with technical leadership and team development.

**Interview principles:**
- Never exaggerate banking experience.
- Distinguish technical leadership from formal people management.
- Use real examples.
- Explain the reasoning behind technical decisions.
- Keep answers natural and concise.
- Never voluntarily disqualify yourself.
