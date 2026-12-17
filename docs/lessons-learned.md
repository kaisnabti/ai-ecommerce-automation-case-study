# Lessons Learned

> What I learned building a multi-platform e-commerce automation system over six delivery phases.

---

## Technical Lessons

### 1. Mockup vs Artwork for Print-on-Demand

AI image generators default to generating **photos of products** — a framed print on a wall, a canvas on a desk. For print-on-demand, the printer takes your image and applies it directly to the surface. If your image is a photo of a framed print, the result is a print of a photo of a print.

**The fix:** Ask for flat print artwork, rule out product scenes and frames, and request a plain background so the design prints cleanly.

**Takeaway:** When AI output feeds a physical production process, the prompt must encode the production constraints — not just the creative intent.

### 2. Concept Isolation in Image Prompts

The pipeline generates multiple product concepts per run, then sends them to an image model for artwork. Without explicit instruction, the model attempts to combine all concepts into a single image — producing incoherent mashups.

**The fix:** Say which idea to use and tell the model to ignore the others. Both halves matter: choosing one without excluding the rest still mixed them.

**Takeaway:** When passing structured multi-option input to a generative model, assume it will try to use everything unless explicitly told not to. Negative instructions ("ignore X") are as important as positive ones.

### 3. Async APIs in Synchronous Orchestrators

Printify's publish endpoint returns immediately with a success response, but the actual sync to Shopify takes approximately 10 minutes. During that window, the `external.handle` field (the Shopify product URL) is `null`. Any downstream step that reads the product immediately after publishing gets nothing.

**The fix:** Insert a 10-minute Delay step between the publish call and the GET request that retrieves the Shopify URL. This is a blunt but reliable solution within Zapier's synchronous execution model.

**Takeaway:** This pattern appears in any async API integration through a synchronous orchestrator. The general solution: `POST (trigger) → Delay (estimated sync time) → GET (verify result)`. If the orchestrator supports webhooks from the upstream service, a callback-based approach is cleaner — but Zapier's webhook support for inbound events from third-party APIs is limited.

### 4. Zapier's Internal Caching

Products created during Zapier test runs get cached internally. That cached data — including images, field values, and timestamps from the test — can persist in production runs for **weeks**. In one case, a test image from an earlier month was appearing in live production runs weeks later.

**The fix:** After modifying any step in a Zap, re-test ALL upstream steps to force Zapier to refresh its internal cache. Testing only the modified step is not sufficient — stale data from untouched upstream steps will propagate.

**Takeaway:** Zapier's caching is invisible and undocumented. Treat any test run as potentially contaminating the cache, and build "cache-bust" re-testing into your deployment checklist.

### 5. Third-Party API Fragility

A third-party design tool's API returned view/edit URLs, not direct image URLs. Getting a downloadable image required a multi-step async export process that was permission-dependent and fragile. The integration failed with access errors that proved unresolvable within the project's constraints.

**The fix:** Abandoned the design tool entirely and replaced it with a direct AI image generation step (OpenAI GPT Image). The replacement was more reliable, faster, and eliminated a dependency.

**Takeaway:** When a third-party integration becomes the bottleneck, evaluate whether the integration is worth maintaining versus replacing the entire approach. Sometimes the cleanest fix is removing the dependency, not debugging it.

### 6. No Native Integration ≠ Impossible

Printify has **no native Zapier integration** for product creation. Many automation builders would stop here and report it as a blocker. But Printify has a well-documented REST API, and Zapier supports custom webhook steps.

**The fix:** Built the entire image upload → product creation → Shopify publish → URL retrieval flow using custom webhook steps with proper auth headers and JSON payloads. The result is indistinguishable from a native integration from the pipeline's perspective.

**Takeaway:** "No Zapier integration" means "no drag-and-drop option." If the service has an API, custom webhooks can replicate any native integration — it just requires understanding the API directly rather than relying on pre-built connectors.

---

## Ways of Working

### 1. Write the Scope Down

Every phase started with a short written scope: what gets built, what does not, and how we know it is finished. It kept both sides on the same page and made each handover simple.

### 2. Deliver in Small Phases

Small phases with a clear result are easier to test and easier to change. The gap between two phases is also a good moment to look at priorities again.

### 3. Send Written Summaries

After each piece of work I sent a short summary of what changed and why. It left a record that someone else could pick up later, and kept calls for decisions only.

### 4. Improve What Already Works

The original system was doing a real job. Building on it step by step was safer than replacing it, and the business could keep running while the work went on.

---

## Process Lessons

### 1. Research Before Estimating

The next phase required affiliate link automation. Initial assessment suggested the affiliate platform's API tier might gate link generation endpoints — which would have made the build much harder.

Research revealed that the platform's affiliate links are **deterministic URL construction**: a simple pattern of `{base_url}/{product_id}/{affiliate_id}/{campaign}`. No API call needed. This completely changed the architecture — simple string concatenation replaced what was expected to be a complex API integration.

**Takeaway:** Always research the technical approach before committing to an estimate. Assumptions about an API can change the size of a project.

### 2. Clean Data Before Automating

The product database had 1,200+ rows, with many missing links, duplicates, API errors saved as data and test records mixed with live ones. Automating on top of that would have repeated the same errors at scale.

The data audit was prioritised before the affiliate build, not alongside it.

**Takeaway:** Automation amplifies whatever it's built on. If the data layer is unreliable, the automation is unreliable — but faster and harder to debug. Always clean the foundation first.

### 3. Document Incrementally, Not as a Phase

One phase was a standalone documentation phase — a complete handover package produced after the build phases. While the output was comprehensive, the approach meant documentation was always retrospective, capturing decisions from memory rather than in the moment.

**Takeaway:** Building documentation incrementally during each phase — capturing decisions, rationale, and architecture as they happen — produces more accurate documentation with less effort. A standalone documentation phase is better than no documentation, but inline documentation is better still.

---

> **Disclaimer:** This case study describes generalised patterns from automation consulting work. Specific implementation details have been adapted for portfolio purposes and do not represent any single client engagement.
