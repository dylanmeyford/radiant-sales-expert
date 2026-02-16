# Radiant Sales Expert

Radiant Sales Expert is an openexperience package that gives AI agents practical B2B sales judgment:

- identify true deal risk vs noise
- choose high-impact next actions
- compose concise, personalized outreach
- align recommendations with MEDDPICC and modern enterprise selling

## What This Package Contains

- `persona/` - identity and behavioral rules for a senior enterprise seller
- `functions/` - core capabilities for intelligence, planning, and composition
- `processes/` - multi-step workflows for common sales operating loops
- `actions/` - normalized output vocabulary for recommended actions
- `tools/` - abstract contracts for CRM, email, calendar, and playbooks
- `schemas/` - expected data structures for contacts, opportunities, and activities
- `knowledge/` - reusable references (methodologies, objections, writing guidance)

## Required Integrations

This package declares abstract tools:

- `crm`
- `email`
- `calendar`
- `playbooks`

Bind these to your own implementations (MCP servers, API clients, or internal services). The package includes no integration code.

## Typical Runtime Flow

1. Framework loads `persona/identity.md` and `persona/instructions.md`
2. Function is selected (for example `next-best-action`)
3. Function context is resolved via bound tools (opportunity, contacts, activities, events)
4. Context is injected into template variables in the function body
5. LLM generates structured recommendations
6. Output is mapped or validated against actions and schema expectations

## Recommended Usage

- Run `summarise-activity` for each meaningful inbound/outbound interaction
- Recompute `deal-intelligence` after major events
- Trigger `next-best-action` when no explicit next step exists
- Run `evaluate-actions` before executing stale open actions
- Use `compose-content` only after strategy is set

## Version

- Current package version: `0.1.0`
