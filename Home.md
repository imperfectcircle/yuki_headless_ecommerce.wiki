# Yuki Headless Ecommerce – Wiki

Welcome to the **Yuki Headless Ecommerce** documentation.

This wiki is the central place to understand **how the project works**, **why certain architectural decisions were made**, and **how to contribute effectively**.

Yuki is a **headless ecommerce backend** built with Laravel, designed around:
- clean domain boundaries
- explicit business rules
- testability
- extensibility (payments, storefronts, integrations)

---

## 🎯 Project Goals

Yuki aims to be:

- **Headless-first**  
  No frontend assumptions. APIs are designed to be consumed by any client (web, mobile, B2B, etc.).

- **Domain-driven**  
  Business logic lives in domain actions, not controllers.

- **Explicit over implicit**  
  Order states, inventory reservation, payments and transitions are intentional and enforced.

- **Developer-friendly**  
  Clear structure, readable code, and predictable flows.

---

## 🧱 High-level Architecture

The project is organized by **domains**, not by technical layers.

Main domains include:
- **Cart** – temporary state, cart token based
- **Catalog** – products, variants, pricing
- **Inventory** – stock and reservations
- **Order** – order creation, lifecycle, state transitions
- **Payments** – providers, intents, webhooks
- **Storefront** – API layer and DTOs

Each domain typically contains:
- Models
- Actions (use cases)
- DTOs
- Events
- Contracts (when applicable)

---

## 🔄 Core Flows

Key business flows documented in this wiki:

- Cart lifecycle
- Checkout flow (guest & registered users)
- Order creation and reservation
- Inventory reservation & timeout
- Payment creation and provider handling

👉 See **Checkout Flow** for a step-by-step breakdown.

---

## 💳 Payments Philosophy

Payments are treated as a **separate domain**, not a side-effect of checkout.

Principles:
- Payment creation is **idempotent**
- Orders can exist independently from payment success
- Providers are resolved dynamically
- Webhooks drive final payment state

Supported providers (extensible):
- Stripe
- PayPal (planned)

---

## 🧪 Testing Strategy

The project relies heavily on:
- Feature tests (checkout, cart, payments)
- Domain-level isolation
- Explicit setup instead of magic factories (for now)

Tests aim to describe **real business scenarios**, not just happy paths.

---

## 🤝 Contributing

Contributions are welcome.

Recommended ways to contribute:
- Improve documentation
- Add tests or edge cases
- Propose architectural improvements via Discussions
- Pick a `good first issue`

Before opening a PR:
1. Check existing **Issues** and **Discussions**
2. Keep changes focused
3. Prefer clarity over cleverness

---

## 📚 Wiki Sections

- **Architecture Overview**
- **Domains Explained**
- **Checkout Flow**
- **Order Lifecycle**
- **Inventory & Reservations**
- **Payments & Providers**
- **Testing Guidelines**
- **Contributing Guide**

---

## 💬 Discussions & Issues

- Use **Discussions** for ideas, questions, and design proposals
- Use **Issues** for concrete, actionable tasks or bugs

If something feels unclear, that’s probably a documentation gap — feel free to point it out.

---

## 🧭 Status

Yuki is under active development.  
Expect evolution, refactoring, and improvements.

Stability comes from **clear rules**, not from freezing the design too early.

---

Happy hacking 👋

