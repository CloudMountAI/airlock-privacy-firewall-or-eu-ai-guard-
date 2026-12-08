# Airlock Privacy Firewall & EU AI Act Guard

An open-source, client-side data privacy firewall and regulatory screening toolkit for developers integrating LLMs into enterprise and public-sector workflows.

## Overview

When connecting applications to frontier AI models, sensitive personal identifiers (PII), banking details, and confidential organisational data are often transmitted in raw prompts. Furthermore, the European Union AI Act imposes strict obligations, including Article 5 prohibitions on manipulative and biometric categorisation systems.

`airlock-privacy-firewall` provides deterministic, zero-server-leakage utilities to sanitize, tokenize, and screen prompts directly on the user's device or at the edge before requests leave the boundary.

## Core Features

- **Client-Side Tokenisation:** Replaces names, emails, phone numbers, IBANs, and custom entities with synthetic placeholders in-memory.
- **Bi-directional Rehydration:** Restores real identifiers into returned model completions locally without persisting unmasked originals to third-party logs.
- **EU AI Act Article 5 Screening:** Built-in heuristic evaluators that identify prohibited AI interaction patterns and generate citational compliance warnings.
- **Zero Telemetry by Default:** Runs entirely in browser runtimes, Cloudflare Workers, or Node environments with no external tracking.

## Quickstart

```bash
npm install @cloudmount/airlock-firewall
