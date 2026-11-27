---
api_specs:
- filename: outworx-openapi-generated.yml
  format: yaml
  label: Outworx API
  slug: outworx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outworx/openapi/_ae-authored/outworx-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, probe, or overload the service in ways that interfere with availability for others
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: AI features (chat, search, auto-generated descriptions, code examples) are powered by third-party large language model providers, currently OpenAI.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.outworx.io/llms.txt
    x-probed: https://outworx.io
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Outworx
provenance_date: '2026-11-10'
provider_name: Outworx
provider_slug: outworx
slug: outworx-ai-preferences
source_date: '2026-11-10'
source_filename: outworx-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.outworx.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Outworx\naid: outworx\nurl: https://docs.outworx.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: AI features (chat, search, auto-generated descriptions, code examples) are powered by third-party large\n    language model providers, currently OpenAI.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, probe, or overload the service in ways that interfere with availability for others\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.outworx.io/llms.txt\n  x-probed: https://outworx.io\n"
source_yaml_url: https://artifacts.apis.io/outworx/ai-preferences/outworx-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Outworx's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Outsourcing
- B2B SaaS
- Consulting
- Technology
---
