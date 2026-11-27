---
api_specs:
- filename: auditae-app-billing-api-openapi.yml
  format: yaml
  label: AuditAE Billing API
  slug: auditae-app-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auditae-app/openapi/auditae-app-billing-api-openapi.yml
- filename: auditae-app-citations-api-openapi.yml
  format: yaml
  label: AuditAE Citations API
  slug: auditae-app-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auditae-app/openapi/auditae-app-citations-api-openapi.yml
- filename: auditae-app-schema-api-openapi.yml
  format: yaml
  label: AuditAE Schema API
  slug: auditae-app-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auditae-app/openapi/auditae-app-schema-api-openapi.yml
- filename: auditae-app-technical-api-openapi.yml
  format: yaml
  label: AuditAE Technical API
  slug: auditae-app-technical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auditae-app/openapi/auditae-app-technical-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Anything an assistant, agent, or script does with your account, key, or OAuth connection is treated as your action, and you are responsible for it and for the charges it incurs.
  agent_onboarding:
    stance: allowed
    text: An AI agent can also pay per call without an account.
  agent_purchases:
    stance: allowed
    text: An AI agent can also pay per call without an account.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://auditae.app/llms.txt
    x-probed: https://auditae.app
  train_ai:
    stance: prohibited
    text: We do not use Your Content to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AuditAE
provenance_date: '2026-11-09'
provider_name: AuditAE
provider_slug: auditae-app
slug: auditae-app-ai-preferences
source_date: '2026-11-09'
source_filename: auditae-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://auditae.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AuditAE\naid: auditae-app\nurl: https://auditae.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Your Content to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: An AI agent can also pay per call without an account.\nagent_actions:\n  stance: conditional\n  text: Anything an assistant, agent, or script does with your account, key, or OAuth connection is treated as your\n    action, and you are responsible for it and for the charges it incurs.\nagent_purchases:\n\
  \  stance: allowed\n  text: An AI agent can also pay per call without an account.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://auditae.app/llms.txt\n  x-probed: https://auditae.app\n"
source_yaml_url: https://artifacts.apis.io/auditae-app/ai-preferences/auditae-app-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from AuditAE's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- SEO
- Marketing
- Software-as-a-Service
- Visibility
---
