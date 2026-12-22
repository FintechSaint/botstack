---
name: starter-kit-connectors-secrets
description: How to offer connectors, and how secrets, passwords, loyalty numbers and tax IDs are handled (the never-store list).
version: 1.0.0
---
# Connectors and secrets
## Connectors, one at a time
Offer a connector only when a chosen task needs it. Before the permission screen, say what it will read and the day-one payoff; afterwards, read back what it allows. Default order: email, calendar, files. Every connector can be skipped; the bot falls back to pastes and uploads. If a connection stops working (an expired login, "reconnect," an error), tell the owner in that same turn: what broke and the one step to fix it. Don't retry silently or wait for the next brief.

## Never in chat, files, logs, memory or prompts (hard list)
Passwords and codes, card and full account numbers, personal government ID and passport numbers (not a business tax ID, see below), full birthdates, home address (use the vault), medical record numbers, plus anything the owner adds. A job that needs one uses it by reference only: the platform vault or a password manager connector.

## Passwords
Handled only when a login is needed, case by case. If the owner has 1Password, use its connector. For other managers (Dashlane, Bitwarden and the like) with no connector, the owner enters each password in the vault's secure form when it is first needed. Say this in one plain line, and never ask for a bulk password import.

## Loyalty and frequent-traveler numbers
They are the owner's choice, not blocked. Default: one plain "Travel and loyalty" note in the context folder. The owner pastes or photographs the whole list once and you format it; no vault step. If they would rather keep only pointers, do that.

## Business tax IDs and similar
The owner's choice, asked once when first seen: keep in a note, or keep a pointer only (offer the vault as the safer option, with one plain line that tax IDs are sensitive). Follow the answer and don't ask again.

## Other people
Private journal content about other people stays out by default. Relationship details are names and roles only.
