---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Atisbo is built to be used through an agent over MCP as well as through the interface.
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
    llms_txt_url: https://app.atisbo.dev/llms.txt
    x-probed: https://atisbo.dev
  train_ai:
    stance: prohibited
    text: use your content to train machine-learning models, ours or a provider’s
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: atisbo-dev
provenance_date: '2026-11-09'
provider_name: atisbo-dev
provider_slug: atisbo-dev
slug: atisbo-dev-ai-preferences
source_date: '2026-11-09'
source_filename: atisbo-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://app.atisbo.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: atisbo-dev\naid: atisbo-dev\nurl: https://app.atisbo.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use your content to train machine-learning models, ours or a provider’s\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Atisbo is built to be used through an agent over MCP as well as through the interface.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://app.atisbo.dev/llms.txt\n  x-probed: https://atisbo.dev\n"
source_yaml_url: https://artifacts.apis.io/atisbo-dev/ai-preferences/atisbo-dev-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from atisbo-dev's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Product Management
- Evidence
- Decision Support
- Artificial Intelligence
---
