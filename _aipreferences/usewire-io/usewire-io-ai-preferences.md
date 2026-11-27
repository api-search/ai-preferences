---
api_specs:
- filename: usewire-io-openapi-generated.yml
  format: yaml
  label: usewire-io API
  slug: usewire-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewire-io/openapi/_ae-authored/usewire-io-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, copy, or reverse engineer the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Transform content into AI-optimized context using machine learning
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://usewire.io/llms.txt
    x-probed: https://usewire.io
  train_ai:
    stance: conditional
    text: We do not use your content to train general AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: usewire-io
provenance_date: '2026-11-10'
provider_name: usewire-io
provider_slug: usewire-io
slug: usewire-io-ai-preferences
source_date: '2026-11-10'
source_filename: usewire-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://usewire.io/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: usewire-io\naid: usewire-io\nurl: https://usewire.io/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not use your content to train general AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Transform content into AI-optimized context using machine learning\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, copy, or reverse engineer the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n\
  \  llms_txt_url: https://usewire.io/llms.txt\n  x-probed: https://usewire.io\n"
source_yaml_url: https://artifacts.apis.io/usewire-io/ai-preferences/usewire-io-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from usewire-io's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- MCP
- Collaboration
- Context
- Platform
---
