Yes man. I went through the **actual uploaded resume**, not just our previous discussion. RAHUL SHAIK.pdf

If I were interviewing you as a **Senior Engineering Manager / Director / CTO**, I would not ask random Node.js questions first. Your resume gives me several **very specific hooks**, and I'd drill into them.

The biggest rule:

> **Anything you put on the resume is fair game.**

And there are a few areas where I'd go **very deep**.

---

# 🔥 1. ACL Digital / Motorola — Highest Priority

Your resume says:

> JWT, JWKS signature verification, automatic key refresh, scope-based authorization, Singleton-based JWKS caching, Mock Keycloak, retry mechanisms, alarm notifications.

This is extremely interviewable.

### Authentication

1. **Walk me through the authentication flow you implemented.**
2. Where does the JWT come from?
3. What exactly is inside a JWT?
4. How do you verify a JWT?
5. What is the difference between **authentication and authorization**?
6. Why did you use **JWKS**?
7. What is JWKS?
8. What is the difference between **JWK and JWKS**?
9. Why can't you simply use one public key?
10. What happens when the signing key is rotated?
11. How did your automatic key refresh work?
12. What happens when JWKS verification fails?
13. Why did you retry?
14. How many times did you retry?
15. What happens if the second attempt also fails?
16. Why did you call the alarm service?
17. What exactly did your middleware validate?
18. How did you validate scopes?
19. Where does the scope come from?
20. How did you prevent unauthorized users from reaching the controller?

### Very important question:

**"Show me the request flow from XDM → Asset Manager → middleware → controller."**

You should be able to explain this on a whiteboard.

```text
Client / XDM
     ↓
HTTP Request
     ↓
JWT in Authorization Header
     ↓
Authentication Middleware
     ↓
Extract Token
     ↓
Verify JWT Signature
     ↓
JWKS
     ↓
Check Claims
     ↓
Check Scope
     ↓
Controller
     ↓
Service / DB
```

---

# 🔥 2. JWKS Singleton — CTO-level follow-up

Your resume specifically says:

> "Singleton-based JWKS caching mechanism"

I'm absolutely asking:

### "Why Singleton?"

Then:

- What problem were you solving?
- Why not fetch JWKS for every request?
- Where is the cache stored?
- What happens when the key expires?
- Is the cache shared between multiple Node.js processes?
- What happens if you have 10 instances of the service?
- Does Singleton work across multiple containers?
- What happens after a Kubernetes/ECS restart?
- Is your cache memory-based or distributed?
- Would Redis be better?
- What happens during key rotation?

This is a **very important area to prepare**.

Because saying "Singleton" on a resume tells an interviewer:

> "Okay, explain your design."

---

# 🔥 3. Mock Keycloak

Your resume says:

> "Built a Mock Keycloak service exposing authentication token and JWKS endpoints."

I'm definitely asking:

**"Why did you build a Mock Keycloak?"**

Then:

1. What problem did it solve?
2. Why couldn't you use the actual Keycloak?
3. What endpoints did your mock expose?
4. How did you generate the JWT?
5. How did your mock generate/provide JWKS?
6. How did you simulate key rotation?
7. How did the Asset Manager consume it?
8. How did you test invalid tokens?
9. How did you test expired tokens?
10. How did you test invalid signatures?
11. How did you test scope failures?

And the killer question:

> **"Your mock generates the token, but in production who generates the token?"**

You already told me you don't know how XDM generates the production token.

So your answer should be honest:

> "The mock was only for development and testing. In the actual environment, the enterprise identity infrastructure handled token issuance. My responsibility was on the Asset Manager side—validating the token, fetching the JWKS, verifying the signature, and checking authorization scopes."

**That answer is strong because it's honest about your boundary.**

---

# 🔥 4. 15+ Enterprise APIs

Your resume says:

> "secure 15+ enterprise APIs."

I'm asking:

**"Give me an example of one API."**

You should be ready with your `/create-agency` example.

Then:

- What HTTP method?
- What does the request look like?
- What does the JWT contain?
- Which scope is required?
- What happens if the token is missing?
- What status code?
- What happens if the scope is missing?
- What status code?
- What happens if signature verification fails?
- Does the controller execute?
- Where is authorization performed?

---

# 🔥 5. Browser Storage Issue

Your resume says:

> "resolved authentication session issues ... browser-side token persistence and storage management."

I'll ask:

**"What exactly was the bug?"**

Then:

- Where was the token stored?
- Cookie or localStorage/sessionStorage?
- Why was the user automatically logged in?
- What happened during logout?
- Why wasn't clearing the application state enough?
- What did you change?
- Why did that fix the problem?
- Any security implications of storing JWT in browser storage?

You need to be careful here because this can turn into a **JWT security discussion**.

---

# 🔥 6. FPLE — Real-Time Chat Transfer

This is probably your **best project for deep technical discussion**.

Your resume says:

> Redis Pub/Sub + Socket.io + ticket ownership + chat history.

I'll ask:

### Architecture

**"Explain the complete chat transfer flow."**

You should be able to explain:

```text
Agent A
   ↓
Transfer Chat
   ↓
Backend
   ↓
Update transfer state
   ↓
Redis Pub/Sub
   ↓
Agent B Dashboard
   ↓
Accept / Reject
   ↓
Update ownership
   ↓
Agent B continues chat
```

Then:

- Why Redis Pub/Sub?
- Why not Socket.io alone?
- Why not polling?
- What does Pub/Sub actually do?
- What happens if Agent B is offline?
- What happens if the Redis subscriber disconnects?
- Is Redis Pub/Sub durable?
- Can messages be lost?
- What happens if Agent B accepts twice?
- How do you prevent two agents from accepting the same chat?
- Where is chat history stored?
- How do you maintain ordering?

Those are **very likely questions**.

---

# 🔥 7. Redis TTL — Auto Chat Expiry

Your resume says:

> Redis TTL + MySQL bulk updates.

I'll ask:

**"Why did you use Redis TTL instead of a cron job?"**

Then:

- What key did you create?
- Why `merchant_id + ticket_id`?
- What happens when a customer sends a message?
- How is TTL refreshed?
- What happens when TTL expires?
- Does Redis automatically update MySQL?
- How do you know which tickets expired?
- What happens if the application is down?
- Why update status to 13?
- Why use bulk update?
- What happens if Redis and MySQL are temporarily inconsistent?

This is another area where you should be very comfortable.

---

# 🔥 8. Redis Duplicate Online Agents

Your resume says:

> eliminated duplicate online registrations.

I'm asking:

**"Why were duplicates happening in the first place?"**

Then:

- What was the Redis key structure?
- How were agent IDs stored?
- Why did duplicates occur?
- Why did you use a Set?
- What is the difference between Redis Set and List?
- How did you retrieve unique agents?
- What was the impact of the duplicate count?
- Could you solve it at insertion time instead of retrieval time?

This is actually a **nice practical production debugging story**.

---

# 🔥 9. MySQL Connection Pool

Your resume says:

> "prevent connection leaks."

I'm immediately asking:

**"Explain a connection leak."**

Then:

- What is a connection pool?
- Why use a pool?
- What happens when connections aren't released?
- How did you discover the problem?
- Why did you use `finally`?
- What happens if the query throws an exception?
- What's the difference between `release()` and `end()`?
- What happens when the pool reaches max connections?
- How do you configure pool size?

You should absolutely prepare this.

---

# 🔥 10. BackOffice — Important

This bullet is easy to overlook:

> "Architected and built a centralized BackOffice ... React.js, Zustand, Node.js, and MySQL ... 10+ merchants."

A CTO will definitely notice this.

Questions:

1. Why did you build a centralized BackOffice?
2. What problem did the fragmented tooling create?
3. What does "10+ merchants" mean?
4. What did you personally build?
5. Why React?
6. Why Zustand?
7. Why not Redux?
8. How did the frontend communicate with Node.js?
9. How did you handle authentication?
10. How were merchant/admin/super-admin permissions handled?
11. How did you structure the backend?
12. How did you make it reusable across merchants?

**Be careful with the word "Architected."**

If you weren't the sole architect, explain your actual contribution clearly.

---

# 🔥 11. Reached — EVPitStop

This section gives me a lot of questions.

### Architecture

> "end-to-end backend services"

I'd ask:

**"Explain the complete user onboarding flow."**

You should explain:

```text
Mobile/Web
   ↓
OTP
   ↓
MSG91
   ↓
User Verification
   ↓
Profile
   ↓
Address
   ↓
Vehicle
   ↓
RC Verification
   ↓
AWS S3 Documents
   ↓
Verified User
   ↓
Subscription
   ↓
Challan Access
```

---

# 🔥 12. MongoDB → PostgreSQL Migration

This is one of the **highest-value questions** in your Reached experience.

I'll ask:

**"Why did you migrate from MongoDB to PostgreSQL?"**

Then:

- What was your MongoDB schema?
- What changed in PostgreSQL?
- How did you model relationships?
- Why Sequelize?
- What problems did you face?
- How did you migrate existing data?
- How did you validate the migrated data?
- What queries changed?
- What did you gain from PostgreSQL?
- What did you lose compared with MongoDB?
- Did you have downtime?
- How did you test the APIs after migration?

And because your resume says:

> "redesigning data models"

I'll definitely ask:

**"Give me an example of one schema that you redesigned."**

---

# 🔥 13. AWS S3

Your resume says:

> AWS S3 for secure storage.

Expect:

- Why S3?
- How does upload work?
- Does frontend upload directly or backend?
- What is a pre-signed URL?
- Why not store files in PostgreSQL?
- How do you secure the bucket?
- Public vs private bucket?
- What IAM permissions did you use?
- How do you prevent unauthorized access?
- How do you handle large files?

---

# 🔥 14. Third-party RC API

You say:

> "validate RC ownership against user profile information."

I'll ask:

**"How exactly did the verification work?"**

Then:

- What data did you send?
- What did the third-party API return?
- How did you compare the name?
- What happens if names don't match?
- What happens if the API is down?
- Timeout?
- Retry?
- How did you handle duplicate requests?
- Did you store the third-party response?

---

# 🔥 15. MSG91 OTP

Expect:

- Why MSG91?
- How did OTP verification work?
- Where did you store OTP state?
- Expiration?
- Retry limit?
- Resend limit?
- What happens if the API fails?
- How did you prevent OTP abuse?
- Did you hash the OTP?

If you don't know something, **don't invent an answer**.

---

# 🔥 16. Subscription / Challan

Your resume says:

> subscription-based access controls.

I'll ask:

**"How did you enforce the subscription?"**

For example:

```text
Request
   ↓
JWT Authentication
   ↓
User
   ↓
Subscription Status
   ↓
Authorized?
   ↓
Challan API
```

Then:

- Where did subscription status live?
- How did you prevent users from bypassing it?
- Did you check it in middleware or controller?
- What happens when subscription expires?

---

# 🔥 17. Node.js — General Questions From Your Resume

Because your resume says Node.js everywhere, expect these.

### Core

- How does Node.js work internally?
- Explain the event loop.
- What are microtasks and macrotasks?
- Promise vs async/await?
- What happens when you perform a DB query?
- Is Node.js single-threaded?
- What is libuv?
- What happens when CPU-heavy work runs?
- How do you handle CPU-intensive operations?
- What are streams?
- What are buffers?
- CommonJS vs ES Modules?
- What is middleware in Express?
- Error-handling middleware?

---

# 🔥 18. REST APIs

Since your summary explicitly says RESTful APIs:

- What makes an API RESTful?
- PUT vs PATCH?
- POST vs PUT?
- 401 vs 403?
- Idempotency?
- Pagination?
- Rate limiting?
- API versioning?
- Validation?
- Centralized error handling?
- Authentication vs authorization?
- How would you secure an API?

---

# 🔥 19. Database Questions

You have **three databases** on the resume.

### PostgreSQL

- Indexes?
- B-tree?
- Composite index?
- When does PostgreSQL use an index?
- EXPLAIN?
- Sequential scan?
- Joins?
- Transactions?
- Isolation levels?

### MongoDB

- Embedded vs referenced documents?
- Indexes?
- Aggregation?
- When would you choose MongoDB?

### MySQL

- Connection pool?
- Transactions?
- Indexing?
- Deadlocks?
- Query optimization?

---

# 🔥 20. Redis

Because Redis is a major part of your resume:

- What is Redis?
- Why Redis instead of PostgreSQL/MySQL?
- Cache vs database?
- TTL?
- Pub/Sub?
- Redis Set vs List?
- Redis Hash?
- Cache invalidation?
- What happens when Redis goes down?
- Is Redis Pub/Sub reliable?
- Redis persistence?
- Redis clustering?
- Redis replication?

---

# 🔥 21. TypeScript

You have TypeScript in your skills.

So I can ask:

- Why TypeScript?
- Interface vs type?
- Union vs intersection?
- Generics?
- `any` vs `unknown`?
- Optional properties?
- Type narrowing?
- Compile time vs runtime?
- Does TypeScript protect your API at runtime?

If you haven't actually used TypeScript heavily in your projects, **don't position it as one of your strongest skills**.

---

# 🔥 22. GraphQL

You put GraphQL on your resume.

So:

> **"Tell me about the GraphQL project you worked on."**

Then:

- Query vs mutation?
- Resolver?
- Schema?
- N+1 problem?
- REST vs GraphQL?
- Authentication?
- Authorization?
- Error handling?

Same with **React, Zustand, Tailwind**.

If they're on your resume, they are fair game.

---

# 🚨 The 5 Areas I'd Prepare FIRST

If I were your interviewer, I'd probably spend most of the interview around these:

### 1️⃣ Motorola Authentication

**JWT → JWKS → key rotation → middleware → scopes → Mock Keycloak**

### 2️⃣ LaiveChat

**Socket.io → Redis Pub/Sub → chat transfer**

### 3️⃣ Redis TTL

**Auto-expiry → Redis → MySQL**

### 4️⃣ MongoDB → PostgreSQL

**Schema redesign → Sequelize → migration**

### 5️⃣ Node.js fundamentals

**Event loop → async → Express → DB → error handling**

---

## And one VERY important thing, man

Your resume is actually giving you a **good interview story**:

**Reached:**  
> "I built backend features from scratch."

↓

**FPLE:**  
> "I handled real-time systems and production problems."

↓

**ACL/Motorola:**  
> "I moved into enterprise authentication and security."

That's a **2-year engineer's growth story**.

Don't try to sound like a 10-year architect.

If I ask you:

> **"Why did you choose Redis Pub/Sub?"**

I want to hear **your actual reasoning**, not a textbook answer.

If you don't know something, say:

> "I haven't worked on that part directly, but this is what I understand..."

That is much better than bluffing.

And based on this resume, **I can run a realistic CTO-level mock interview with you**, starting with the resume questions most likely to expose gaps. We can go **one question at a time**, and I'll challenge your answer like a real interviewer rather than teaching you the answer first.
