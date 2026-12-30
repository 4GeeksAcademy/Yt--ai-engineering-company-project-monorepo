# Project brief: TrackFlow

## Company and business

TrackFlow provides warehouse operations and last-mile delivery for e-commerce brands in the United States and Spain. Its warehouses are in Los Angeles and Zaragoza. The service covers inventory storage, order picking and packing, shipping through carrier partners, and returns.

The company has about 130 employees. Its customers include both e-commerce brands (B2B) and package recipients (B2C). TrackFlow Tech is responsible for building the systems, integrations, and automation needed to make the logistics operation more reliable and scalable.

The source of truth for the company scenario is [`BRIEFING.md`](../BRIEFING.md). The briefing contains an inconsistency in the CEO's surname: it names Thomas Harry in the company overview and Thomas Espinoza in the executive section. Do not silently choose one; ask for clarification if a task needs the name.

## Business problems

- The Los Angeles and Zaragoza warehouses use different systems and lack shared, real-time inventory visibility.
- Carrier assignment and shipment tracking are largely manual, with performance data not yet structured.
- Returns require manual decisions and inconsistent product inspection.
- Customer support handles repetitive B2B and B2C requests without unified ticketing or a knowledge base.
- Customer and executive reporting is assembled manually from disconnected systems.
- People operations and onboarding differ across the two countries and rely on manual requests.
- The legacy technical environment has undocumented integrations and limited centralized observability.

## Company direction

The scenario describes a need for connected systems, automation, reliable operational data, and better visibility across both countries. These are business goals, not authorization to invent a specific application or technology for this milestone.

## Current milestone scope

This milestone establishes coding-agent context and working rules. It does not ask for product applications or APIs. Future placement is:

- Public company website: `uis/website`
- Internal company application: `uis/backoffice`
- APIs and backend services: `services/`

Do not create a parallel application tree.
