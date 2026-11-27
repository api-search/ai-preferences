---
api_specs:
- filename: taskhawktech-com-opaque-event-interface-openapi.json
  format: json
  label: TaskHawk Opaque Event Interface
  slug: taskhawk-opaque-event-interface
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhawktech-com/openapi/taskhawktech-com-opaque-event-interface-openapi.json
- filename: taskhawktech-com-billing-api-openapi.yml
  format: yaml
  label: TaskHawk Systems Billing API
  slug: taskhawktech-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhawktech-com/openapi/taskhawktech-com-billing-api-openapi.yml
- filename: taskhawktech-com-events-api-openapi.yml
  format: yaml
  label: TaskHawk Systems Events API
  slug: taskhawktech-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhawktech-com/openapi/taskhawktech-com-events-api-openapi.yml
- filename: taskhawktech-com-governance-api-openapi.yml
  format: yaml
  label: TaskHawk Systems Governance API
  slug: taskhawktech-com-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhawktech-com/openapi/taskhawktech-com-governance-api-openapi.yml
- filename: taskhawktech-com-media-api-openapi.yml
  format: yaml
  label: TaskHawk Systems Media API
  slug: taskhawktech-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhawktech-com/openapi/taskhawktech-com-media-api-openapi.yml
- filename: taskhawktech-com-shield-api-openapi.yml
  format: yaml
  label: TaskHawk Systems Shield API
  slug: taskhawktech-com-shield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhawktech-com/openapi/taskhawktech-com-shield-api-openapi.yml
- filename: taskhawktech-com-signup-api-openapi.yml
  format: yaml
  label: TaskHawk Systems Signup API
  slug: taskhawktech-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhawktech-com/openapi/taskhawktech-com-signup-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated systems may use only the approved programmatic payment interfaces described in Section 6.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: An authorized agent, service, or software workflow may use an approved machine-payment interface when that interface is currently offered and enabled for the account.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://taskhawktech.com/llms.txt
    x-probed: https://taskhawktech.com
  train_ai:
    stance: prohibited
    text: Use nonpublic TaskHawk technical material, customer data, or controlled Service artifacts to train or improve an AI model, or for an unrelated secondary use, without the applicable owner's written authorization.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: TaskHawk Systems
provenance_date: '2026-11-10'
provider_name: TaskHawk Systems
provider_slug: taskhawktech-com
slug: taskhawktech-com-ai-preferences
source_date: '2026-11-10'
source_filename: taskhawktech-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://taskhawktech.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TaskHawk Systems\naid: taskhawktech-com\nurl: https://taskhawktech.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use nonpublic TaskHawk technical material, customer data, or controlled Service artifacts to train or improve\n    an AI model, or for an unrelated secondary use, without the applicable owner's written authorization.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Automated systems may use only the approved programmatic\
  \ payment interfaces described in Section 6.\nagent_purchases:\n  stance: conditional\n  text: An authorized agent, service, or software workflow may use an approved machine-payment interface when that\n    interface is currently offered and enabled for the account.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://taskhawktech.com/llms.txt\n  x-probed: https://taskhawktech.com\n"
source_yaml_url: https://artifacts.apis.io/taskhawktech-com/ai-preferences/taskhawktech-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from TaskHawk Systems's own page on 2026-11-10.
synthetic: false
tags:
- AI Governance
- Agent Security
- Runtime Enforcement
- Policy Enforcement
- Provenance
- Compliance
- Prompt Injection Detection
- Media Attestation
- Post-Quantum Cryptography
- Formal Verification
- x402
- L402
- Machine Payments
- MCP
- A2A
- Agent-Native
- Government
- Defense
---
