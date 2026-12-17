# DOCK™ — Developer Overview

> **Discover → Explore → DOCK → Keep**  
> A personal information layer for the physical world.

**Project owner:** Future by Fie  
**Project stage:** Proof of concept / browser-based MVP  
**Repository:** https://github.com/Future-By-Fie/DOCK  
**Live demo:** https://future-by-fie.github.io/DOCK-/  
**Document status:** Collaboration presentation — exploratory, not a technical specification or agreement.

---

## 1. The opportunity

Useful information is often encountered in a physical place: at a trade show, in a museum, at a hotel, in a property or inside a store. People may scan a QR code, open a page and read the information — but what happens when they want to keep it, compare it or return to it later?

**DOCK explores a simple idea: let people collect useful information from the places they visit, without requiring a new app installation.**

A business or venue publishes an Information Hub. A visitor opens it from a URL or QR code, explores its information and saves selected items to a personal collection called **My Drops**.

The ambition is to make information encountered in the real world easier to discover, retain and use.

## 2. How the experience is intended to work

1. **Discover** — A visitor encounters a QR code or link at a physical location.
2. **Explore** — The link opens a mobile-friendly Information Hub in the browser.
3. **DOCK** — The visitor saves an item that is useful or interesting.
4. **Keep** — Saved items are available in My Drops, with their source hub and last-updated information.

The first proposed market entry is trade shows and exhibitions: visitors can retain product information after a conversation or visit, while exhibitors may eventually gain consent-based insight into meaningful interest.

Other possible settings include museums, hotels, properties, offices, retail and public spaces. These are opportunities to investigate, not validated markets.

## 3. What exists today

The repository contains a working browser-based proof of concept. The current MVP demonstrates:

- Mobile-first Information Hubs using fictional example content.
- Deep-linkable hub URLs suitable for use behind QR codes.
- Product, event and guide information with external source links.
- DOCK / undock interactions and a My Drops collection.
- Source hub and last-updated information on saved items.
- A browser-local Hub Studio for creating hubs and information items.
- Local demo funnel counters for Discover → Explore → Dock.
- Browser localStorage persistence.
- Pure state/domain functions with automated Node.js tests.
- GitHub Actions validation for tests and production build.

**Try it:** https://future-by-fie.github.io/DOCK-/

The demo is intentionally lightweight. It is an exploration of the interaction model, not a deployed multi-tenant service.

## 4. Current technical foundation

The codebase is deliberately small and dependency-light:

| Area | Current implementation |
|---|---|
| Frontend | JavaScript ES modules |
| Development/build | Vite |
| Data examples | Synthetic data in src/data.js |
| Domain and state logic | src/model.js |
| UI and navigation | src/main.js |
| Styling | src/style.css |
| Tests | Node.js built-in test runner, test/model.test.js |
| CI | GitHub Actions workflow, .github/workflows/quality.yml |
| Persistence | Browser localStorage |

### Run locally

Requires Node.js 20+.

```bash
npm install
npm run dev
npm test
npm run build
```

The current architecture is a starting point, not a prescribed long-term stack. We are open to reasoned technical proposals as the product requirements become clearer.

## 5. What is not built yet

It is important to be clear about the distance between the demo and a production product.

The current MVP does **not** include:

- A production backend or hosted content management system.
- Real business accounts, authentication or tenant permissions.
- Server-side persistence or synchronization across devices.
- A production QR-code generator or NFC/Bluetooth integration.
- Verified analytics, consent management or lead-capture workflows.
- Production security, operational monitoring or service-level guarantees.

Custom hubs and saved items are stored in the browser where they were created. Sharing a locally created hub URL with another device does not transfer its content. Seeded demo hubs are fictional. No interaction analytics are transmitted from the demo.

Do not enter sensitive or confidential information into the demo.

## 6. The development challenges

The next stage is not simply to add more screens. It is to turn a convincing interaction concept into a reliable service.

### Priority A — Product and system foundations
- Define the core data model for organizations, venues, hubs, items and saved items.
- Design backend persistence, versioning and stable public hub URLs.
- Establish authentication, authorization and tenant boundaries.
- Decide how anonymous collections can work, and where optional accounts add value.

### Priority B — Publishing and visitor experience
- Build a business-facing CMS for creating and maintaining hubs.
- Make QR generation and deep-link handling part of the publishing workflow.
- Define how saved information is refreshed when a source item changes.
- Test accessibility, responsive behavior and performance on real devices.

### Priority C — Trust, privacy and commercial pilots
- Design consent-based lead capture rather than assuming visitor identity.
- Define privacy-preserving analytics and clear data retention rules.
- Review security and privacy before handling real business or visitor data.
- Run a focused pilot with an event organizer or venue and measure actual behavior.

The order should be validated with collaborators and potential pilot customers. It is a working roadmap, not a fixed delivery commitment.

## 7. Who we would like to meet

We are interested in conversations with people who can help shape and build the next stage:

- **Full-stack developers** interested in product architecture, data models and service design.
- **Frontend engineers** who care about fast, accessible mobile web experiences.
- **Backend / cloud engineers** who can help evaluate persistence, identity, permissions and scale.
- **Product-minded technical co-founders** who want to explore the opportunity beyond implementation.
- **UX and service designers** who can test the visitor and publisher journeys.
- **Event organizers and venue operators** who can help validate a real-world pilot.

You do not need to fit every category. A clear point of view and relevant experience are more useful than a long list of technologies.

## 8. How a conversation could begin

We suggest starting with a focused technical and product discussion:

1. Explore the live demo and review the repository.
2. Identify what feels useful, unclear or technically fragile.
3. Discuss the most important assumptions to validate with a pilot.
4. Sketch a possible architecture and a realistic first development milestone.
5. If there is mutual interest, agree on scope, responsibilities, ownership, access and commercial terms in writing before any contribution work begins.

We are building a network of potential collaborators first. Contact or interest does not imply a job offer, funding commitment, guaranteed project role or request to wait for future funding. We do not ask people to carry out unpaid development work as a condition of being considered.

**Interested in discussing DOCK?** Visit [Future by Fie's Build with Us page](https://www.future-by-fie.com/build-with-us.html) and tell us what part of the opportunity interests you.

## 9. Project status and intellectual property

DOCK is an early-stage Future by Fie concept and proof of concept. The repository is public for evaluation; it is **not currently offered under an open-source license**. Public visibility does not grant permission to copy, modify, redistribute or commercially exploit the material.

Please read [COLLABORATION.md](../COLLABORATION.md) before proposing code or other contributions. Any collaboration, access to non-public material, licensing, ownership of new work, confidentiality, compensation or commercial participation must be discussed and agreed separately in writing before work begins.

This presentation is not a legal agreement, employment offer, investment offer or guarantee that the roadmap will be delivered. Technical feasibility, market demand and third-party rights have not been fully validated.

---

**Future by Fie**  
*Independent innovation studio and idea generator.*
