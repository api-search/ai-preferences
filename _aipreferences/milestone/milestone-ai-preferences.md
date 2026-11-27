---
api_specs:
- filename: milestone-openapi-generated.yml
  format: yaml
  label: Milestone API
  slug: milestone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milestone/openapi/_ae-authored/milestone-openapi-generated.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://mstone.ai/llms.txt
    x-probed: https://mstone.ai
  train_ai:
    stance: prohibited
    text: Licensor will not use Customer Data to train artificial intelligence or machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Milestone
provenance_date: '2026-11-10'
provider_name: Milestone
provider_slug: milestone
slug: milestone-ai-preferences
source_date: '2026-11-10'
source_filename: milestone-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mstone.ai/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Milestone\naid: milestone\nurl: https://mstone.ai/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Licensor will not use Customer Data to train artificial intelligence or machine learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://mstone.ai/llms.txt\n  x-probed:\
  \ https://mstone.ai\n"
source_yaml_url: https://artifacts.apis.io/milestone/ai-preferences/milestone-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Milestone's own page on 2026-11-10.
synthetic: false
tags:
- AI Spend
- Agent Governance
- AI Productivity
- AI Governance
- KPI Dashboards
---
