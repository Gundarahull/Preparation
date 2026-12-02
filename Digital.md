Absolutely, man. Let's focus **only on ACL Digital → Motorola / Asset Manager** and prepare answers for every question I listed earlier.

I'll keep the answers in **your own-story style** — simple, interview-ready, and without claiming things you didn't actually build.

# ACL Digital / Motorola — Interview Q&A

## 1. Tell me about the authentication system you built.

**Answer:**

> "I built the authentication and authorization middleware for the Asset Manager service from scratch. The Asset Manager receives requests from another microservice, XDM, with a JWT token in the Authorization header. My middleware validates the JWT using the JWKS public keys, handles key rotation by refreshing the JWKS when verification fails, and then checks the required scopes before allowing the request to reach the controller."

---

## 2. Explain the complete authentication flow.

Draw this if they ask you in an interview:

```text
XDM
 ↓
Asset Manager API
 ↓
JWT Middleware
 ↓
Extract JWT
 ↓
Verify JWT signature using JWKS
 ↓
If verification fails → Refresh JWKS → Retry
 ↓
Check scopes
 ↓
Controller
 ↓
Business logic
```

### Say:

> "XDM calls the Asset Manager API and sends the JWT in the Authorization header. The request first enters my authentication middleware. The middleware verifies the JWT signature using the cached JWKS keys. If verification fails because the signing key may have rotated, it refreshes the JWKS and retries once. If it succeeds, I then validate the required scope. Only after authentication and authorization succeed does the request reach the controller."

---

# 3. Where does the JWT come from?

This is where you need to be careful.

You told me you **don't know exactly how XDM generates the production token**.

So say:

> "The production token was issued through the enterprise authentication infrastructure. My responsibility was on the Asset Manager side. I consumed the JWT from the Authorization header and validated it using the JWKS keys."

Don't say:

❌ "I generated the production JWT."

You didn't.

---

# 4. What exactly is inside a JWT?

A JWT has three parts:

```text
HEADER.PAYLOAD.SIGNATURE
```

### Header

Contains information such as:

```json
{
  "alg": "RS256",
  "kid": "key-123"
}
```

### Payload

Contains claims:

```json
{
  "sub": "user123",
  "scope": "agency:create user:create",
  "exp": 1234567890
}
```

### Signature

Used to verify that the token wasn't modified.

### Interview answer:

> "A JWT contains a header, payload, and signature. The header contains information such as the signing algorithm and key ID, the payload contains claims such as subject, expiry and scopes, and the signature allows us to verify that the token was signed by the trusted issuer."

---

# 5. How do you verify a JWT?

Simple:

```text
JWT
 ↓
Read kid
 ↓
Find matching public key in JWKS
 ↓
Verify signature
 ↓
Validate claims
 ↓
Authorize scope
```

Say:

> "I use the key information from the JWT header to identify the appropriate public key from JWKS and verify the token signature. After signature verification, I also validate relevant claims such as expiry and then perform scope-based authorization."

---

# 6. Authentication vs Authorization?

Very common.

### Authentication

> **Who are you?**

Example:

```text
Is this JWT valid?
```

### Authorization

> **What are you allowed to do?**

Example:

```text
Does this token have agency:create scope?
```

### Interview answer:

> "Authentication verifies the identity of the caller, while authorization checks whether that authenticated caller has permission to perform a particular operation."

---

# 7. Why did you use JWKS?

Your answer:

> "Because the authentication system uses asymmetric signing keys. The Asset Manager needs the corresponding public key to verify the JWT signature. JWKS provides the public keys and also supports key rotation, so the service doesn't have to rely on one hardcoded public key."

That's a strong answer.

---

# 8. What is JWKS?

**JWKS = JSON Web Key Set.**

It's basically a collection of public keys.

Think:

```text
JWKS
 ├── Public Key A
 ├── Public Key B
 └── Public Key C
```

JWT:

```text
kid = B
```

Asset Manager:

```text
JWKS
 ↓
Find Key B
 ↓
Verify JWT
```

### Interview answer:

> "JWKS is a JSON Web Key Set containing public keys used to verify tokens. The JWT contains a key ID, or kid, which helps identify the correct key."

---

# 9. JWK vs JWKS?

Easy:

**JWK = one key**

**JWKS = collection of keys**

```text
JWK
 ↓
one JSON Web Key

JWKS
 ↓
JWK
JWK
JWK
```

Say:

> "JWK represents a single JSON Web Key, while JWKS is a set containing multiple JWKs."

---

# 10. Why can't you simply use one public key?

Because keys can rotate.

Imagine:

```text
Monday:
Key A

Wednesday:
Key B
```

If your application permanently uses Key A:

```text
New JWT signed with Key B
        ↓
Key A can't verify it
        ↓
Authentication failure
```

JWKS allows your application to obtain the current public keys.

---

# 11. What happens when the signing key is rotated?

This is one of your **most important questions**.

Your flow:

```text
JWT verification
      ↓
FAIL
      ↓
Refresh JWKS
      ↓
Get latest keys
      ↓
Retry verification
      ↓
Success
```

Say:

> "When verification fails, one possible reason is that the identity provider has rotated its signing key. In my middleware, I refresh the JWKS keys and retry the verification once. If the new key is available, verification succeeds."

Don't say every verification failure **must** mean rotation.

Say:

> **"One possible reason is key rotation."**

That's technically safer.

---

# 12. Why did you cache JWKS?

Without caching:

```text
Request 1 → JWKS API
Request 2 → JWKS API
Request 3 → JWKS API
Request 4 → JWKS API
```

That's unnecessary network traffic.

Your approach:

```text
First request
 ↓
Fetch JWKS
 ↓
Cache keys

Next requests
 ↓
Use cached keys
```

Say:

> "I cached the JWKS keys so we didn't need to make a network request for every API request. This reduced unnecessary calls to the identity service and improved authentication efficiency."

---

# 13. Why Singleton?

Your implementation had a Singleton class.

Say:

> "I used a Singleton so that the JWKS cache would have a single shared instance within the Asset Manager Node.js process. This prevents different parts of the application from creating separate JWKS cache instances."

### If they push:

**"Does Singleton share the cache across multiple servers?"**

Answer:

> "No. A Singleton is only shared within the same Node.js process. If the application is running across multiple instances, each instance would have its own memory cache."

🔥 This is an excellent distinction to know.

---

# 14. What happens if you have 10 Asset Manager instances?

Your in-memory Singleton exists separately:

```text
Instance 1 → JWKS cache
Instance 2 → JWKS cache
Instance 3 → JWKS cache
...
Instance 10 → JWKS cache
```

They don't share memory.

Say:

> "The Singleton would not create a globally shared cache across instances. Each Node.js process would have its own cache. For a distributed cache requirement, I would consider something like Redis."

---

# 15. What happens when the application restarts?

Memory cache disappears.

```text
Application
 ↓
Restart
 ↓
JWKS cache empty
 ↓
Fetch JWKS again
 ↓
Cache it
```

Say:

> "Because the cache is in application memory, it is lost when the process restarts. The application can simply fetch the JWKS again and rebuild the cache."

---

# 16. What happens when JWKS verification fails?

Your flow:

```text
Verify
 ↓
Failed
 ↓
Refresh JWKS
 ↓
Retry once
 ↓
Success → continue
Failure → authentication failure
```

And based on your implementation:

> "If the second attempt also fails, the request is rejected and the failure handling flow triggers the alarm service."

---

# 17. Why retry?

Say:

> "The retry was mainly to handle a possible signing-key rotation. The cached key may be outdated, so refreshing JWKS gives the middleware a chance to obtain the latest public key."

---

# 18. How many times did you retry?

**One retry.**

You specifically told me:

> first verification failure → refresh mock Keycloak/JWKS → retry → second failure → alarm.

So:

> "I implemented one refresh-and-retry attempt rather than continuously retrying."

---

# 19. What happens if the second attempt fails?

Your answer:

> "The request is rejected because the token couldn't be successfully verified, and the failure handling flow triggers the alarm service so the failure can be monitored."

---

# 20. What is the purpose of the alarm service?

Don't overclaim.

Say:

> "The alarm service was used to notify the relevant system or team about repeated authentication failures after the retry also failed. The idea was to distinguish a temporary key-refresh issue from a persistent authentication problem."

---

# 21. What exactly did your middleware validate?

You can say:

> "The middleware handled JWT validation, signature verification using JWKS, key refresh on verification failure, and scope-based authorization before allowing the request to reach the controller."

If asked about every JWT claim:

Don't invent.

Say:

> "The exact claims validated depended on the API requirements, but the important parts of my implementation were signature verification and scope-based authorization."

---

# 22. Where does the scope come from?

The scope is generally a claim in the token.

Example:

```json
{
  "scope": "agency:create user:create"
}
```

Then:

```text
/create-agency
       ↓
Required scope
agency:create
       ↓
JWT scope
       ↓
MATCH?
```

Say:

> "The required scope is associated with the API, and the middleware checks whether the authenticated token contains the required scope before allowing the request to continue."

---

# 23. How did you prevent unauthorized users from reaching the controller?

This is a very good question.

Your middleware sits before controller:

```text
Request
 ↓
JWT Middleware
 ↓
Authentication
 ↓
Authorization
 ↓
Controller
```

If authentication fails:

```text
Middleware
 ↓
401
```

If authorization fails:

```text
Middleware
 ↓
403
```

Controller is never reached.

Say:

> "I placed the authentication and authorization middleware before the controller. If the token is invalid or the required scope is missing, the middleware terminates the request, so the controller isn't executed."

---

# 24. Give me an example API.

Use your actual example:

```text
/create-agency
```

Say:

> "For example, we had APIs such as create-agency. XDM calls the Asset Manager API with the JWT in the Authorization header. The middleware verifies the token, refreshes JWKS and retries if necessary, checks the required scope, and only then allows the request to enter the create-agency controller."

---

# 25. What if the JWT is missing?

Say:

> "The request should be rejected during authentication because there is no token to validate. The controller should not be reached."

Typically:

```text
401 Unauthorized
```

---

# 26. What if JWT signature is invalid?

```text
JWT
 ↓
Signature verification
 ↓
FAIL
 ↓
Refresh JWKS
 ↓
Retry
 ↓
FAIL
 ↓
Reject
```

Typically:

```text
401 Unauthorized
```

Say:

> "The request is rejected because the token cannot be trusted."

---

# 27. What if JWT is valid but scope is missing?

This is different.

Authentication:

```text
PASS
```

Authorization:

```text
FAIL
```

Typically:

```text
403 Forbidden
```

Say:

> "The token is valid, so authentication succeeds, but the caller doesn't have permission for that API. Therefore authorization fails and the controller isn't called."

---

# 28. Why 401 vs 403?

Memorize this:

```text
401 → Who are you? → I don't accept your authentication.

403 → I know who you are → But you don't have permission.
```

Example:

```text
Invalid JWT → 401

Valid JWT + missing scope → 403
```

---

# 29. Why did you build Mock Keycloak?

This is probably the **most important Mock Keycloak answer**.

Say:

> "At that time, the actual Keycloak infrastructure wasn't available for our development environment. Since my Asset Manager authentication middleware depended on token and JWKS endpoints, I created a mock service exposing those endpoints so I could develop and test the authentication flow without waiting for the actual infrastructure."

Excellent.

---

# 30. What endpoints did your Mock Keycloak expose?

You told me:

> token and JWKS APIs.

So:

> "The mock exposed token and JWKS endpoints. The token endpoint allowed us to obtain a JWT for testing, and the JWKS endpoint exposed the public key information required by Asset Manager for signature verification."

---

# 31. How did you test invalid tokens?

You can safely say conceptually:

> "I tested scenarios such as invalid or unverifiable tokens, missing authorization, scope failures, and key-refresh scenarios to make sure the middleware rejected requests correctly."

Don't invent exact automated test cases if you didn't write them.

---

# 32. How did you simulate key rotation?

This is something we need to be careful about because you told me you created the mock but didn't explain the exact implementation.

If you actually changed the signing key in the mock, you can say:

> "The mock allowed us to simulate the situation where the signing key changes, so Asset Manager's cached JWKS would become stale and the refresh-and-retry path could be tested."

If you **didn't actually implement key rotation simulation**, don't claim you did.

Say:

> "The production scenario involved key rotation, and my middleware handled refresh and retry. The mock primarily gave us the token and JWKS endpoints needed for development."

That's safer.

---

# 33. What happens if the Mock Keycloak is unavailable?

Think:

```text
Asset Manager
      ↓
JWKS request
      ↓
Mock Keycloak unavailable
```

The middleware can't refresh the keys.

Your answer:

> "If the cached key is unavailable or refresh fails, authentication cannot safely proceed with a new key. The request should fail rather than bypassing signature verification."

**Never say:**

❌ "If Keycloak is down, we allow the request."

Absolutely not.

---

# 34. Why not hardcode the public key?

Because enterprise key rotation.

Say:

> "Hardcoding a public key would make key rotation difficult because the application would need a deployment or configuration change whenever the key changes. Using JWKS allows the application to obtain the current public keys dynamically."

---

# 35. How would you improve your authentication system today?

This is a **great senior-level question**.

Your answer:

> "Today I would add stronger observability around authentication failures, metrics for JWKS refreshes and verification failures, and distributed caching if the service runs across many instances. I would also make the retry and refresh behavior configurable and ensure there are clear timeouts around calls to the identity service."

Notice:

You're not saying:

> "My old implementation was bad."

You're saying:

> "With today's experience, I'd improve it."

---

# 36. What did you personally build?

This question is **extremely important** because you're working in a 12-member backend team.

Don't say:

> "I built the authentication architecture for the whole company."

Say exactly:

> "My specific contribution was implementing the Asset Manager authentication middleware from scratch, including JWT verification, JWKS retrieval and caching, refresh-and-retry handling, scope-based authorization, and the Mock Keycloak service used for development."

That's believable and strong.

---

# 37. What was the most difficult part?

I'd answer:

> "The challenging part was handling key rotation correctly. We couldn't simply validate against one cached key because the signing key could change. I had to make the middleware refresh the JWKS and retry verification while still making sure invalid tokens were rejected."

That's a good story.

---

# 38. Why not fetch JWKS on every request?

Answer:

> "That would create unnecessary network calls and add latency to every authenticated request. Caching the keys allows normal requests to verify tokens locally and only refresh the keys when needed."

---

# 39. Does JWT verification require calling Keycloak every time?

**No.**

This is important.

Once you have the public key:

```text
JWT
+
Public Key
↓
Local signature verification
```

You don't need to ask Keycloak:

> "Is this JWT valid?"

for every request.

That's one of the benefits of JWT + asymmetric cryptography.

---

# 40. Is JWT encrypted?

**Usually, no.**

JWT is generally **signed**, not encrypted.

So don't put sensitive secrets in a normal JWT payload just because it's encoded.

Say:

> "A standard signed JWT provides integrity and authenticity, not confidentiality. The payload is encoded and can be decoded, so sensitive information shouldn't be placed there unless an encrypted token mechanism is specifically being used."

---

# 41. What is key rotation?

Simple:

```text
Old:
Private Key A → signs JWT

New:
Private Key B → signs JWT
```

The identity provider publishes the corresponding public keys through JWKS.

Asset Manager refreshes:

```text
JWKS
 ↓
New Public Key B
 ↓
Verify new JWT
```

---

# 42. Why is `kid` important?

JWT header can contain:

```json
{
  "kid": "abc123"
}
```

`kid` = **Key ID**.

It tells the verifier:

> "Which public key should you use?"

So:

```text
JWT kid = abc123
       ↓
JWKS
       ↓
find abc123
       ↓
public key
       ↓
verify signature
```

This is one of the details I'd expect you to know if you mention JWKS in your resume.

---

# 43. What happens if someone modifies the JWT payload?

Suppose original:

```json
{
  "scope": "read"
}
```

Attacker changes it:

```json
{
  "scope": "admin"
}
```

The signature no longer matches.

```text
Modified JWT
    ↓
Signature verification
    ↓
FAIL
```

So they can't simply modify the scope and become an admin.

That's the fundamental purpose of the signature.

---

# 44. Why scope-based authorization?

Imagine:

```text
Token A:
scope = agency:read

Token B:
scope = agency:create
```

For:

```text
POST /create-agency
```

you require:

```text
agency:create
```

Token A:

```text
❌ 403
```

Token B:

```text
✅ Continue
```

That's more granular than simply saying:

```text
logged-in = allowed
```

---

# 45. What happens if the token is expired?

This should be rejected.

You can say:

> "The JWT's expiry claim should be validated as part of token validation. An expired token shouldn't be allowed to access the protected API."

Typically:

```text
401 Unauthorized
```

---

# 46. Why middleware instead of putting this in every controller?

Excellent architecture question.

Without middleware:

```text
Controller A
 → auth code

Controller B
 → auth code

Controller C
 → auth code
```

Duplicate code.

With middleware:

```text
Request
 ↓
Auth Middleware
 ↓
Controller
```

Reusable.

Say:

> "Authentication and authorization are cross-cutting concerns, so middleware gives us a reusable place to enforce them consistently before requests reach individual controllers."

---

# 47. What if one API requires a different scope?

Middleware can receive/configure the required scope.

Conceptually:

```text
/create-agency
required → agency:create

/create-user
required → user:create
```

The authentication logic remains common while authorization requirements vary by API.

---

# 48. What if JWKS endpoint is slow?

Don't wait forever.

A good production system should have:

```text
timeout
 ↓
failure handling
 ↓
reject safely
```

You can say:

> "The JWKS call should have a timeout so an authentication request doesn't hang indefinitely. If refreshing the keys fails, the request should fail securely rather than bypassing verification."

---

# 49. What happens if Redis is used for the JWKS cache?

If interviewer asks:

> "Why didn't you use Redis?"

Say:

> "For our requirement, the JWKS cache was local to the Asset Manager process, so an in-memory Singleton was sufficient. If we needed a shared cache across multiple instances, Redis would be an option."

**That's a very mature answer.**

---

# 50. Final CTO Question: "What would you do differently today?"

This is the answer I'd want from you:

> "I would keep the core middleware approach, but I would improve observability and distributed behavior. I'd add metrics and structured logs around token verification failures, JWKS refreshes and authentication latency. If the service scaled across many instances, I'd also evaluate a distributed caching strategy instead of relying only on process-level memory."

---

# 🧠 Your ACL Interview Cheat Sheet

If you remember nothing else, remember this:

```text
XDM
 ↓
JWT
 ↓
Asset Manager
 ↓
JWT Middleware
 ↓
JWKS
 ↓
Verify Signature
 ↓
Failure?
 ├── No → Check Scope
 │          ↓
 │       Controller
 │
 └── Yes
       ↓
   Refresh JWKS
       ↓
      Retry
       ↓
   ┌───┴────┐
 Success   Failure
    ↓         ↓
 Check      Reject
 Scope      + Alarm
```

And the **5 sentences I want you to be able to say without thinking**:

1. **"My contribution was building the Asset Manager authentication middleware from scratch."**
2. **"We used JWKS so the service could verify JWT signatures and handle signing-key rotation."**
3. **"I cached the JWKS keys using a Singleton to avoid fetching them for every request."**
4. **"When verification failed, I refreshed the JWKS and retried once to handle a possible key rotation."**
5. **"After authentication, I checked the required scopes before allowing the request to reach the controller."**

If you can explain those five naturally, **your Motorola project becomes a very strong 2-year-backend-engineer interview story.**
