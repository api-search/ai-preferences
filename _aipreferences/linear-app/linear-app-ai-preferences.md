---
api_specs:
- filename: linear-app-openapi-generated.yml
  format: yaml
  label: Linear API
  slug: linear-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linear-app/openapi/_ae-authored/linear-app-openapi-generated.yml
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
    stance: conditional
    text: To the extent Customer accesses or uses any artificial intelligence or machine learning features or functionality made available through the Service (collectively, “AI Services”), such use shall be governed by Linear’s AI Services Addendum
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://linear.app/llms.txt
    x-probed: https://linear.app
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
name: Linear
provenance_date: '2026-11-09'
provider_name: Linear
provider_slug: linear-app
slug: linear-app-ai-preferences
source_date: '2026-11-09'
source_filename: linear-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://linear.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Linear\naid: linear-app\nurl: https://linear.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: To the extent Customer accesses or uses any artificial intelligence or machine learning features or functionality\n    made available through the Service (collectively, “AI Services”), such use shall be governed by Linear’s AI\n    Services Addendum\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://linear.app/llms.txt\n  x-probed: https://linear.app\n"
source_yaml_url: https://artifacts.apis.io/linear-app/ai-preferences/linear-app-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Linear's own page on 2026-11-09.
synthetic: false
tags:
- Project Management
- Issue Tracking
- Productivity
- Software-as-a-Service
- GraphQL
- Developer Tools
- Agents
---
