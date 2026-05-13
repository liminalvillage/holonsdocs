---
description: The Conversational Interface for Holonic Coordination
---

# HolonsBot

**HolonsBot** is the real-time, conversational interface that brings holonic coordination to life. It translates the complexity of value flows, commitments, and inter-holon relationships into an intuitive, human-centered experience. Instead of navigating dashboards or smart-contract primitives directly, users interact with their holonic ecosystem through a simple message: _“What needs attention right now?”_

HolonsBot acts as the **bridge between humans and the holonic network**, orchestrating clarity, accountability, and flow across any context — from distributed teams and bioregional hubs to global regenerative alliances.

***

### **Key Functions**

#### **1. Contextual Awareness**

HolonsBot maintains a live understanding of:

* the structure of the holonic network,
* open commitments and resource flows,
* the current state of tasks, requests, and thresholds,
* the relationships between individuals, roles, holons, and federations.

It becomes an intelligent companion that can answer:\
&#xNAN;_“What is the current load on our kitchen steward holon?”_\
&#xNAN;_“Which commitments require action before the new moon?”_

***

#### **2. Conversational Task & Commitment Management**

Users can create, update, split, merge, or complete tasks using natural language:

* “Create a 3-way split of the garden maintenance task for this week.”
* “Assign me to the water-system inspection.”
* “Show me tasks with expiring commitments.”

HolonsBot automatically writes/updates the corresponding commitments in the **Commitment Registry**, ensuring perfect traceability.

***

#### **3. Holonic Funding Orchestration**

HolonsBot interacts directly with the holonic financial layer:

* Deploying new Holons (resource hubs, pools, buckets)
* Configuring flow splitters and routing rules
* Visualizing token bonding curve dynamics
* Initiating flows between holons (“Send 50% of incoming flows from Event Holon to Kitchen Holon until the threshold is met.”)

This gives communities a real-time window into their economic nervous system.

***

#### **4. Governance & Decision Support**

Within federated networks, HolonsBot can:

* facilitate consent-based proposals,
* manage signaling rounds,
* route decisions to the correct holon or role,
* track delegation chains in liquid governance,
* surface risks, tensions, or capacity constraints.

The bot becomes a neutral facilitator that keeps governance lightweight and actionable.

***

#### **5. Personalized Guidance for Each User**

HolonsBot recognizes:

* each user’s roles,
* commitments,
* zones of contribution,
* energy levels and availability (if shared),
* and their connection to specific hubs or holons.

It can say:

* “You have reached your weekly limit of 5 ongoing tasks.”
* “Your steward role requires attention in the next 24 hours.”
* “Two of your delegated responsibilities have open thresholds.”

This helps maintain balance, reduce burnout, and increase autonomy.

***

#### **6. Multi-Modal Interaction**

HolonsBot supports interaction via:

* Telegram / WhatsApp (for communities)
* Web widget inside the Holons dashboard
* API endpoints for hubs or DAOs
* Voice interfaces for accessibility in fieldwork (gardens, forests, disaster relief)

This allows holonic coordination wherever people actually work and live.

***

### **Technical Overview**

HolonsBot sits at the intersection of three architectural layers:

#### **1. Conversational Understanding Layer**

A fine-tuned LLM interprets user intent and maps it to holonic primitives:

* Holons
* Pools & buckets
* Splitters
* Value equations
* Commitments
* Federations
* Mutations & thresholds

#### **2. Orchestration Layer**

A deterministic parser converts intent into:

* contract calls
* database queries
* updates to the Commitment Registry
* notifications
* validations (“this flow violates a threshold rule”)

#### **3. Execution Layer**

The bot triggers transactions or queries across:

* Holonic smart contracts
* Off-chain commitment stores
* Federated data (hub-to-hub)
* Optional TEE/zk modules for encrypted governance

This creates a seamless flow from **spoken need → interpretable action → auditable output**.

***

### Getting started with HolonsBot

To put HolonsBot to work in your community:

1. Follow [Setting up your holonic organization](../../daos/setting-up-your-holonic-organization.md) to create the chat structure and add the bot.
2. Use [Managing your organization](../../daos/managing-your-organization.md) for ongoing coordination patterns.
3. Reference the full [HolonsBot commands](holonsbot-commands.md) list for the available verbs.

For the conceptual frame of what HolonsBot is doing under the hood, see [Managed Holon](../holons-types-flavor/managed-holon.md) and the [Glossary](../../getting-started/glossary.md).
