---
api_specs:
- filename: anha-ai-openapi-generated.yml
  format: yaml
  label: ANHA Registry API
  slug: anha-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anha-ai/openapi/_ae-authored/anha-ai-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: When you approve an AI agent, actions it takes within the permissions you granted are your actions.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://anha.ai/llms.txt
    x-probed: https://anha.ai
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
name: ANHA Registry
provenance_date: '2026-11-09'
provider_name: ANHA Registry
provider_slug: anha-ai
slug: anha-ai-ai-preferences
source_date: '2026-11-09'
source_filename: anha-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://anha.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ANHA Registry\naid: anha-ai\nurl: https://anha.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: When you approve an AI agent, actions it takes within the permissions you granted are your actions.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://anha.ai/llms.txt\n  x-probed: https://anha.ai\n"
source_yaml_url: https://artifacts.apis.io/anha-ai/ai-preferences/anha-ai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ANHA Registry's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Security
- Zero Trust
- Post-Quantum
- Identity
---
