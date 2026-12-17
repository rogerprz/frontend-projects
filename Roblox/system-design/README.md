# Roblox frontend system design\n\n## Practice priority

| Priority | Problem | Evidence | Practice |
| --- | --- | --- | --- |
| 1 | Creator analytics dashboard | Explicit PDF example | Full 60-minute whiteboard |
| 2 | Modular frontend with flags and on-demand bundles | Explicit PDF example | Full 60-minute whiteboard |
| 3 | Virtual-item storefront with recommendations and A/B tests | Explicit PDF example | Full 60-minute whiteboard |
| 4 | Search/autocomplete or reusable dropdown | Standard frontend case-study category; local search exercises | 30-minute component design |
| 5 | Experience discovery / people feed | Standard feed case study; local People Feed | 45-minute app design |
| 6 | Social polling with live results | Your saved design prompt | 30-minute design |
| 7 | Collaborative Kanban or document viewer | Adaptation of your local exercises | 30-minute stretch drill |

If time is tight, finish 1–3 and one component drill. Prefer drawing and narrating a complete design over building another coding solution.

## A 60-minute mock structure

Suggested allocation, not Roblox’s official timing:

| Minutes | Deliverable |
| --- | --- |
| 0–5 | Clarify users, top flows, scope, freshness, devices, permissions, scale assumptions |
| 5–12 | Draw browser shell, routes/components, state/cache, API layer, server boundary and CDN |
| 12–22 | Define entities, state ownership, query keys and concrete request/response shapes |
| 22–40 | Walk one read and one mutation/update end to end; deep-dive on two relevant risks |
| 40–50 | Failure recovery, accessibility, rendering/performance and rollout |
| 50–55 | Summarize tradeoffs, simpler alternative, testing and monitoring |
| 55–60 | Interviewer questions / follow-ups |

A useful structure is Requirements → Architecture → Data model → Interfaces → Optimizations (RADIO). [GreatFrontEnd’s framework](https://www.greatfrontend.com/front-end-system-design-playbook/framework) and the [Front End Interview Handbook](https://www.frontendinterviewhandbook.com/front-end-system-design) explain it. Use it as a checklist, not a script; adapt to interviewer direction.

For every problem produce: a component diagram, state ownership table, two API/event shapes, a successful flow, a failed flow, and three decisions with alternatives. Ask “what user requirement makes this extra complexity necessary?” before adding a service or library.

## 1. Creator analytics dashboard

**Hello Interview study links:** [Metrics Monitoring — Premium](https://www.hellointerview.com/learn/system-design/problem-breakdowns/metrics-monitoring) is the closest domain match: dashboards, metric queries, filters, aggregations, and time ranges. Pair it with [Real-time Updates](https://www.hellointerview.com/learn/system-design/patterns/realtime-updates). These are supporting system/backend designs; add the component hierarchy, browser state, rendering and UX from this prompt.

**Prompt:** Design a web dashboard for creators to monitor an experience, with live updates, filters, and pagination. This prompt is from the PDF; the details here are proposed mock requirements.

**Clarify first:** Which metrics need seconds-level updates versus daily aggregates? One experience or several? Date ranges/time zones? Table sorting/filtering? Permissions? Public sharing? Target browsers and low-end devices?

**Practice scope:** Metric cards, a time-series chart, a paginated table, date/platform filters, loading/error/empty states, and a visible data timestamp. Choose a freshness target with the interviewer.

**Draw:** DashboardRoute → FilterBar + MetricCards + ChartPanel + MetricsTable. Keep shareable filters in the URL, server results in a query cache, and temporary chart hover/selection local. Treat authentication/permission checks as a server responsibility with corresponding client UX.

**Invented API contract to sketch:**

```text
GET /experiences/{id}/metrics?from=...&to=...&platform=...&cursor=...
-> { series: [{ timestamp, value }], rows: [...], nextCursor, asOf, version }

Live event:
{ eventId, experienceId, filterKey, metric, timestamp, value, version }
```

**Deep dives:** Compare conditional polling with SSE or WebSockets based on freshness and communication direction. Define snapshot-to-stream handoff, deduplication, reconnect/resume or full refetch, stale-event rejection, and filter-change cancellation. Explain how table updates avoid shifting the user’s current page. Bound chart points, table DOM size, cache memory and incoming update frequency.

**Failure injection:** The chart endpoint fails while cards succeed; connection drops for a minute; an old filter request finishes last; group permissions change. Explain per-panel recovery and an honest stale-data label.

**Review context:** Roblox’s [analytics overview](https://create.roblox.com/docs/production/analytics) describes creator metrics, while its [analytics dashboard docs](https://create.roblox.com/docs/production/analytics/analytics-dashboard) show filters and charts. These support product familiarity, not claims about interview questions or required live-update architecture. Your local 05-product-api-requests and 13-group-activity exercises provide partial-failure and grouping practice.

## 2. Modular frontend with feature flags

**Hello Interview supporting links:** [Caching](https://www.hellointerview.com/learn/system-design/core-concepts/caching) for configuration freshness/invalidation and [Real-time Updates](https://www.hellointerview.com/learn/system-design/patterns/realtime-updates) for configuration propagation. These cover supporting concepts, not a worked modular frontend or feature-flag design. No direct Hello Interview case study was verified.

**Prompt:** Architect a frontend that loads feature bundles on demand behind feature flags. Explicit PDF example; the scenario below is a mock extension.

**Clarify first:** One team or independent deployments? Routes or embeddable widgets? Flag consistency for logged-in users? Offline behavior? Browser support? Deployment cadence? Is SSR needed?

**Practice scope:** Shared shell, authenticated routing, common UI tokens/components, deferred feature modules, stable feature interfaces, flag evaluation, telemetry, and rollback.

**Draw:** AppShell → Router → FlagBoundary → lazy FeatureModule. Draw separate error/loading boundaries around feature areas and identify who owns shared dependencies, API clients and user state.

**Invented contracts:**

```text
GET /client-config?appVersion=...
-> { configVersion, assignments: { creatorDashboardV2: "control" }, expiresAt }

Feature interface:
mount({ userContext, apiClient, telemetry, config }) -> cleanup()
```

**Deep dives:** Start with route-level code splitting; justify microfrontends only if organizational/deployment constraints require them. Explain dependency versions, shared React ownership, cache-busted asset manifests, backward-compatible APIs and old clients during deployment. Decide what happens when flags arrive late or configuration is unavailable. Treat flags as rollout controls; authorization must still be enforced by servers.

**Failure injection:** Flag enables a chunk that returns 404; a new module crashes; assignment changes between server render and hydration; a shared dependency upgrade breaks one feature. Show fallback UI, compatible asset retention, telemetry and a kill-switch path.

**What to explain aloud:** “The simplest design meets today’s deployment needs. Independent deployability adds costs, so I would introduce it only if the team boundaries require it.”

## 3. Virtual-item storefront

**Hello Interview study link:** [Ticketmaster](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster) is an adjacent commerce problem for browsing, booking/purchase flows and contention. It is not a virtual-item storefront or frontend recommendations/A/B-testing walkthrough. Pair it with [GreatFrontEnd Marketplace](https://www.greatfrontend.com/questions/system-design/e-commerce-amazon), the closer frontend exercise.

**Prompt:** Design a virtual-item storefront with personalized recommendations and A/B tests. Explicit PDF example; proposed practice scope follows.

**Clarify first:** Public/indexable pages? Signed-in recommendations? Categories, sorting and pagination? Price/currency rules? Purchase confirmation? Accessibility? Experiment assignment and exposure tracking?

**Draw:** StoreRoute → Search/Filters + ItemGrid + ItemDetails + Recommendations + PurchaseDialog. Separate public catalog caching from user-specific ownership, balance and recommendations. Define URL state, query cache and mutation state.

**Invented contracts:**

```text
GET /items?query=...&category=...&cursor=...
-> { items: [{ id, title, thumbnail, price, currency }], nextCursor }

POST /purchases
{ itemId, quotedPriceVersion, idempotencyKey }
-> { purchaseId, status, ownershipVersion }
```

**Deep dives:** Compare public-page SSR/hybrid delivery with CSR for signed-in controls. Plan image sizing/loading, bounded grids, pagination, cache invalidation and delayed recommendations. Keep purchases pending until authoritative server confirmation; if a timeout leaves status unknown, reconcile rather than blindly submit another purchase. Explain price changes and repeat clicks.

**Failure injection:** Recommendations fail; purchase succeeds but response is lost; stale cache says an item is available; experiment service is slow. Keep browsing useful, prevent duplicate submissions and avoid cross-user cache leakage.

**Experiment discussion:** Stable assignment, consistent render variants, exposure only when actually shown, conversion attribution and performance/error guardrails. Use the [GreatFrontEnd marketplace prompt](https://www.greatfrontend.com/questions/system-design/e-commerce-amazon) for a related exercise; its solution is marked Premium.

## 4. Search/autocomplete and reusable dropdown

**Hello Interview supporting links:** [Facebook Post Search](https://www.hellointerview.com/learn/system-design/problem-breakdowns/fb-post-search) for search-system/API context and [Caching](https://www.hellointerview.com/learn/system-design/core-concepts/caching) for cache tradeoffs. Neither is an autocomplete/dropdown UI walkthrough. Use [GreatFrontEnd Autocomplete](https://www.greatfrontend.com/questions/system-design/autocomplete) for the direct frontend case study.

**Suggested practice, not a confirmed Roblox question.** Design a reusable experience-search combobox with server results, keyboard selection, clear/loading/error states and reusable styling.

Clarify large remote data versus small local lists; prefix versus fuzzy search; single/multi-select; localization and input-method composition. Define props/events, controlled/uncontrolled state, highlighted item versus selected value, focus ownership and stale request handling.

Sketch query + locale cache keys, bounded cache lifetime, debounce, cancellation, response sequencing, Arrow/Enter/Escape behavior, accessible labels and focus restoration. For a generic actions menu, explain how semantics differ from a search combobox rather than treating all popups identically.

Failure injection: request A returns after request B; an item disappears while selected; input clears with a request in flight; list is too large to render at once.

Study the [GreatFrontEnd autocomplete case study](https://www.greatfrontend.com/questions/system-design/autocomplete). Your local 03-react-debounced-search, 06-employee-search and 08-debounce exercises cover pieces of this. Optional LeetCode 1268 refreshes suggestion data structures; it does not cover the full UI architecture.

## 5. Experience discovery / people feed

**Suggested adaptation:** Design a paginated feed of experience or person cards with search/filtering, images and optimistic follow/save actions.

Clarify freshness, ranking ownership, infinite scroll versus explicit pagination, back-navigation restoration and accessibility. Model entities separately from ordered page IDs; key results by filter/cursor; deduplicate overlapping pages. Explain scroll anchors, bounded DOM, image placeholders, request deduplication and recovery from failed actions.

Failure injection: a new item arrives at the top while the user reads; the next page contains duplicates; a follow succeeds but a retry response arrives late; navigation restores the wrong filter.

Start with local 07-people-feed. Compare browser-side design with [GreatFrontEnd News Feed](https://www.greatfrontend.com/questions/system-design/news-feed-facebook). Hello Interview’s [FB News Feed](https://www.hellointerview.com/learn/system-design/problem-breakdowns/fb-news-feed) is a complementary backend-oriented walkthrough; use it to understand the API boundary, then redraw the browser architecture yourself.

## 6. Social polling with live results

**From your saved prompt:** Extend SystemDesign/practiceDesign.md into an embeddable poll with vote submission and live results.

Clarify anonymous/authenticated voting, one vote versus changeable votes, embed hosts, result visibility and update freshness. Model Poll, Option, Vote and result version. Define initial fetch, vote mutation and result updates; distinguish authoritative server vote rules from client-side click prevention.

Failure injection: duplicate vote clicks, disconnected browser, closed poll during submission and repeated/out-of-order result events. Discuss optimistic display versus confirmed results, widget isolation and loading multiple polls on one page.

Your existing note lists users, voting, sharing and analytics but stops before architecture. Complete those missing sections. GreatFrontEnd’s [case-study catalog](https://www.greatfrontend.com/front-end-system-design-playbook) also lists a Poll Widget; several catalog solutions are Premium.

## 7. Collaborative Kanban or document viewer

**Stretch adaptation of your files:** Extend 01-react-kanban-board to multiple users, or extend 17-json-to-react into a schema-driven document viewer.

For Kanban, define task/column IDs, ordering, move operations, operation IDs, versions, conflict responses and optimistic rollback/reconciliation. Distinguish reconnect recovery from real-time delivery.

For the renderer, define document schema versions, supported node registry, fallback for unknown types, safe content boundaries, immutable data, and bounded work for very large trees. Discuss module compatibility with the document schema. Add editing/collaboration only if requested.

Failure injection: two users move the same task; an old document references an unsupported node; a huge document blocks interaction. State what is deliberately outside the core scope.

## Reuse your local material

Local paths were checked on 2026-11-13. Source inspection identifies useful material, not proof that saved implementations are correct.

| Existing material | How to reuse for Monday |
| --- | --- |
| ~/Sites/coding-algorithms/SystemDesign/systemDesign.md | Reuse requirements, API sketches and tradeoff narration. It emphasizes backend capacity/DB choices; redirect the deep dive to browser concerns for this interview. |
| ~/Sites/coding-algorithms/SystemDesign/practiceDesign.md | Social polling starting point; incomplete design, good mock prompt. |
| ~/Sites/coding-algorithms/SystemDesign/Elevator.ts and SimpleElevator.ts | Optional object/state modeling refresher; lower priority than frontend mocks. |
| ~/Sites/frontend-projects/Roblox/05-product-api-requests | Independent request states, stale responses, cancellation and retries. |
| ~/Sites/frontend-projects/Roblox/03-react-debounced-search and 06-employee-search | Search state, API races, reusable components and result UX. |
| ~/Sites/frontend-projects/Roblox/07-people-feed | Pagination, action states and feed UX. |
| ~/Sites/frontend-projects/Roblox/01-react-kanban-board and 17-json-to-react | State ownership, optimistic updates or schema-driven composition. |
| ~/Sites/frontend-projects/Roblox/09-request-concurrency and 13-group-activity | Bounded fetches, grouping and derived data. |

### Optional LeetCode refreshers from your repository

These are small data-structure exercises, not confirmed Roblox questions or substitutes for a frontend design round. Spend at most a short refresher session after the three PDF mocks.

| Local folder under ~/Sites/leetcode-solutions/ | Problem | Design connection |
| --- | --- | --- |
| 0146-lru-cache | [146. LRU Cache](https://leetcode.com/problems/lru-cache/) | Bounded cache eviction; discuss freshness separately. |
| 1268-search-suggestions-system | [1268. Search Suggestions System](https://leetcode.com/problems/search-suggestions-system/) | Search indexing and prefix candidates. |
| 0362-design-hit-counter | [362. Design Hit Counter](https://leetcode.com/problems/design-hit-counter/) | Rolling metric windows; local README available, official statement Premium. |
| 0359-logger-rate-limiter | [359. Logger Rate Limiter](https://leetcode.com/problems/logger-rate-limiter/) | Suppressing repeated logs/events; not a complete distributed rate limiter. |
| 0588-design-in-memory-file-system | [588. In-Memory File System](https://leetcode.com/problems/design-in-memory-file-system/) | Tree/path data modeling for an asset explorer. |
| 0981-time-based-key-value-store | [981. Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) | Timestamped values; distinguish historical lookup from network event conflict resolution. |

## Sources checked: what to study and access limits

Checked on 2026-11-13. These resources supply practice patterns, not evidence that Roblox will ask their exact questions.

| Source checked | Specific material | Use and access observed |
| --- | --- | --- |
| Gmail + attached Roblox PDF | November 4 format change; PDF pp. 4–6; November 16 invitation | Primary source for your round, duration, focus and three example prompts. |
| [Hello Interview WhatsApp](https://www.hellointerview.com/learn/system-design/problem-breakdowns/whatsapp) | Messaging design walkthrough | Public written content was readable. Practice requirements/API/reliability, then add client state and UI details. |
| [Hello Interview FB News Feed](https://www.hellointerview.com/learn/system-design/problem-breakdowns/fb-news-feed) | Feed design walkthrough | Public written content was readable; mainly useful for server/API context. |
| [Hello Interview Real-time Updates](https://www.hellointerview.com/learn/system-design/patterns/realtime-updates) | Live-update pattern | Public intro and headings available; full video marked Premium. Use for dashboard/chat transport discussion. |
| [Hello Interview Guided Practice](https://www.hellointerview.com/practice/overview) | Stepwise architecture practice with feedback | Advertises a free Bitly trial and Premium unlock for the full catalog. Catalog checked; no paid session was started or evaluated. |
| [GreatFrontEnd RADIO](https://www.greatfrontend.com/front-end-system-design-playbook/framework) | Frontend interview structure | Public framework; best starting structure for this round. |
| [GreatFrontEnd Autocomplete](https://www.greatfrontend.com/questions/system-design/autocomplete) and [News Feed](https://www.greatfrontend.com/questions/system-design/news-feed-facebook) | Browser-focused worked examples | Substantial written material readable publicly; sketch first, then compare. |
| [GreatFrontEnd Marketplace](https://www.greatfrontend.com/questions/system-design/e-commerce-amazon) and [catalog](https://www.greatfrontend.com/front-end-system-design-playbook) | Storefront, dropdown, table, poll and collaboration prompts | Marketplace and many additional solutions marked Premium. Prompt visibility is not full-solution access. |
| [Front End Interview Handbook](https://www.frontendinterviewhandbook.com/front-end-system-design) | Frontend design overview | Public; listed by Roblox’s PDF as an unaffiliated prep resource. |
| [Frontend Mastery](https://frontendmastery.com/posts/frontend-system-design-interview-guide/) | Frontend system-design interview guide | Public guide; supplementary communication and architecture review. |
| [CodeSignal whiteboard help](https://support.codesignal.com/hc/en-us/articles/19676212784791-Using-CodeSignal-s-First-Party-Whiteboard) | Whiteboard access and tools | Public instructions; learn opening, drawing and navigating the whiteboard before Monday. |
| [Roblox Careers](https://careers.roblox.com/interviewing-at-roblox) | Official interview hub | Public hub checked; the retrieved page did not expose detailed systems-design guidance, so use your attached PDF for specific scope. |
| [Roblox Creator Hub analytics](https://create.roblox.com/docs/production/analytics/analytics-dashboard) | Charts, filters and product context | Public product docs; useful to make the dashboard scenario concrete. |
| [Google Core Web Vitals](https://developers.google.com/search/docs/appearance/core-web-vitals) | LCP, INP, CLS definitions | Public reference for performance terminology. |
| Your three local repositories + LeetCode | Saved design notes, frontend exercises and listed LeetCode READMEs | Local inspection completed; premium LeetCode statement availability varies. |

Recommendation for this weekend: prioritize the PDF examples plus GreatFrontEnd for frontend depth; use Hello Interview selectively for the communication and API/reliability portions. No purchase is required to practice the custom prompts above.

## Friday → Monday practice plan

- [ ] Friday 2026-11-13: Review PDF pp. 4–6, RADIO and whiteboard controls. Do the dashboard mock once; record the two weakest decisions.
- [ ] Saturday 2026-11-14: Do modular frontend and storefront mocks. After each, compare one related resource and redraw the weakest flow.
- [ ] Sunday 2026-11-15: Do one cold 60-minute mock from prompts 1–3. Add a short autocomplete/dropdown drill. Rehearse failure recovery, rendering choice and rollout for each.
- [ ] Monday 2026-11-16: Review your diagrams and tradeoffs, prepare two recent-project walkthroughs, test Zoom/CodeSignal and join the correct invitation.

### Self-review checklist (practice aid, not Roblox’s scoring rubric)

- [ ] I clarified users, scope and measurable freshness/performance needs.
- [ ] My component and API diagram makes state ownership and data flow explicit.
- [ ] I can walk the first load, a user action and a recovery flow end to end.
- [ ] I justified rendering, transport, cache and pagination choices with alternatives.
- [ ] I covered loading/error/empty/stale UI, keyboard access, localization and browser constraints.
- [ ] I addressed code splitting, large DOM/data sets and unnecessary rerenders.
- [ ] I explained feature flags, rollout, user-visible metrics and error monitoring.
- [ ] I summarized the main tradeoff without overbuilding backend infrastructure.

The PDF names rendering modes, hydration, resilience, state, caching/revalidation, optimistic/offline behavior, browser performance, accessibility, localization, flags and telemetry. Be ready to connect these to an actual user flow rather than recite a list.

