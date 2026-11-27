---
api_specs:
- filename: squiredocs-com-openapi-generated.yml
  format: yaml
  label: squiredocs-com API
  slug: squiredocs-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squiredocs-com/openapi/_ae-authored/squiredocs-com-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Service offers AI-assisted features powered by third-party providers (currently Anthropic, Google, and OpenAI). To provide these features, the content needed for your request is sent to those providers.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://squiredocs.com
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
name: squiredocs-com
provenance_date: '2026-11-10'
provider_name: squiredocs-com
provider_slug: squiredocs-com
slug: squiredocs-com-ai-preferences
source_date: '2026-11-10'
source_filename: squiredocs-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://squiredocs.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: squiredocs-com\naid: squiredocs-com\nurl: https://squiredocs.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Service offers AI-assisted features powered by third-party providers (currently Anthropic, Google, and\n    OpenAI). To provide these features, the content needed for your request is sent to those providers.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://squiredocs.com\n"
source_yaml_url: https://artifacts.apis.io/squiredocs-com/ai-preferences/squiredocs-com-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from squiredocs-com's own page on 2026-11-10.
synthetic: false
tags:
- Open Source
- Collaboration
- AI Agents
- Real-Time
- Documentation
---
