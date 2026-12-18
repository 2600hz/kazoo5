# What's New in Kazoo 5

**Same platform you know. A whole lot more underneath it.**

Here's what's new, what's smarter, and what's simply gone because it was old baggage.

---

## A Modern Foundation

**1. One big app collection became a clean set of parts.**
Kazoo 5 separated apps into their own repos, and cleaned up cross-contamination across the codebase. Cleaner code, cleaner releases, cleaner upgrades.

**2. Riding Erlang/OTP 26.**
From OTP 21 straight through to 26 — years of runtime wins, scheduler improvements, and security fixes absorbed into your platform. OTP 26 also brings support for modern OpenSSL, giving Kazoo stronger cryptography and broader compatibility out of the box.

**3. Hello, RHEL 9 (Rocky Linux).**
The deployment stack stepped off its CentOS-era platform and onto Rocky Linux 9, which receives maintenance and security updates until 2032. Your platform now sits on a base you can confidently plan around.

**4. Dependencies got a second look — lots of them.**
No frozen legacy stack anymore: Runtime, AMQP, TLS, HTTP, push, and more were systematically reevaluated, upgraded, or retired.

**5. A tougher engineering safety net.**
Dialyzer everywhere, per-module performance tests, extra static analysis, and release builds pinned to exact OTP versions. Less glamorous than a shiny feature — far more important for stability.

**6. Serverless blob storage.**
Kazoo attachments are improved---media and large objects can live in modern object-storage services.

---

## Distributed Robustness

**7. Erlang distribution is no longer exposed.**
Kazoo nodes no longer need a broad mesh of Erlang distribution ports opened between machines. That's an operational win — and a security one, since fewer open ports means a smaller attack surface.

**8. Raft algorithm means more robust cluster consensus.**
Kazoo 5 adopted Raft so critical distributed workloads can elect leaders and replicate state, instead of betting everything on one lucky node. This also means that clusters should have an odd number of nodes and zones for proper quorum.

---

## The SIP Stack is Streamlined

**9. From front door to castle walls with brains.**
Kamailio went from "mostly a SIP proxy" to a genuine real-time routing and security layer, taking more advantage of its powerful SBC capabilities.

**10. FreeSWITCH adds itself to the cluster.**
Kamailio auto-creating dispatcher entries isn't new — that behavior existed in v4. What's new is that FreeSWITCH nodes in the zone are now detected by `ecallmgr` and added to the dispatcher automatically, with no manual `sup` command required. Add or remove call-processing capacity and the routing table takes care of itself.

**11. Authorization at the edge.**
Auth decisions moved right to the SIP edge and became genuinely programmable, with extension points, auth methods, and trusted classification overrides. No more unnecessary load on FreeSWITCH---Kamailio handles the auth with maximized speed and efficiency.

**12. Anti-flood, built in and improved.**
DoS protection is now an extensible part of the SIP edge architecture.

**13. Obsolete TLS? Not welcome here.**
Kazoo now requires TLS 1.2+ at the SIP edge.

**14. Kamailio is upgraded.**
Explicit 5.7+ support and ongoing configuration work keep the SBC current and modernized.

**15. NAT and registrations, hardened.**
Contact aliases, remote registrations, NAT ordering, AOR metadata, and registrar caching were reworked for better security, performance, and reliability.

---

## Real-Time Media and Call Control

**16. Stream live call audio straight to a WebSocket.**
Improved from v4, the Pivot application handles streaming call media out over WebSockets in real time — perfect for AI, transcription, analytics, and for those super-cool integration projects you haven't even thought of yet.

**17. Recording grew up.**
Recording has matured: status via API, conference recording events, silence detection, conference metadata, and fast-pickup handling turned recording from a checkbox into an observable platform capability.

---

## Events That Actually Scale

**18. Events got a scalability rewrite.**
Real-time event delivery was rebuilt to stop doing duplicate work that nobody needed. Multiple apps now efficiently share an event listener per node, rather than every app setting up their own private line.

**19. Notifications that cross the cluster.**
Federated WebSocket notifications mean events work across distributed Kazoo infrastructure — not just inside one local box.

**20. Blackhole: subscribe to what you need.**
Channel events over WebSockets are configurable, and more efficiently handled. No more drinking from a firehose!

**21. Cheaper lookups on hot paths.**
`ets:select` gave way to direct `ets:lookup`, plus targeted fixes for high-load scenarios.

**22. Parallel number updates.**
Bulk number operations now run concurrently instead of one at a time. Carriers and migrations, this one's for you. This was a major pain point in v4, now solved.

**23. Non-blocking AMQP workers.**
Crossbar API ops no longer stall waiting around on messaging operations.

---

## Push Notifications, Done Right

**24. FCM v1.**
Kazoo moved to Firebase Cloud Messaging v1 — Android push now runs on Google's current, supported interface.

**25. APNs token authentication.**
Apple push was rebuilt around token-based auth and dynamic push types/topics.

**26. Push you can actually see.**
Kazoo can now tell you whether a push was attempted or succeeded — and correlate AMQP message IDs with APNs IDs. No more fire-and-forget faith!

---

## Security, Everywhere

**27. MFA, built into the platform.**
Multi-factor authentication is a first-class part of Crossbar's management and API layer.

**28. Entitlements and capabilities.**
Access is now controlled by what a customer or user is actually *allowed to use* — not by whether an API endpoint happens to exist. This provides greater security and safety.

**29. A sustained security pass.**
Tighter simple authz, allowed-proxy-IP authentication, expiring password recovery, webhook and Pivot hardening. Security moved into the architecture instead of sitting at one perimeter.

**30. Stricter JSON.**
Duplicate keys are rejected and schema validation is enforced. Kazoo would rather complain than quietly accept something ambiguous.

---

## Data You Can Trust

**31. The lost-update race is gone.**
Concurrent CouchDB writes no longer risk silently overwriting or resurrecting each other's changes — conflicts are refetched and updates reapplied.

**32. Rock-solid database plumbing.**
Years of fixes to Couchbeam/Hackney, including a chunked-response hang that could leave processes waiting forever.

---

## Less Baggage

**33. API v1 is officially retired.**
Along with a pile of long-deprecated and error-prone modules — `cb_bulk`, legacy provisioners, and friends. 5.x didn't just add features; it deleted a lot of legacy history that shouldn't be dragged forward.

---

## Feedback That Drives Fixes and Supportability

**34. Call-quality reporting API.**
Applications can now feed real-world call-quality issues back into the platform, instead of leaving operators to correlate everything manually.

---

## The Big Picture

Three primary things:

- **Kazoo talks a lot less.** Years of commits spent removing unnecessary internal messages, lookups, serialization, and hops add up to dramatically better density and stability at scale.
- **The edge got smart, and more powerful and efficient.** Intelligence, security, registration awareness, and routing decisions moved into Kamailio where they belong.
- **Security became architecture, not an accessory.** MFA, entitlements, TLS floors, anti-flood, stricter parsing, more secure clustering, and a modern supported OS base across every layer.

**Kazoo 5 is much more than "Kazoo v4.3, but newer." It's a major rework of the platform, built to be more scalable, more secure, and even more reliable.**
