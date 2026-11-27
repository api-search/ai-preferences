---
api_specs:
- filename: underly-analyses-api-openapi.yml
  format: yaml
  label: Underly Analyses API
  slug: underly-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/underly/openapi/underly-analyses-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to reverse-engineer, scrape, or extract underlying models or data structures
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Underly reads statements automatically, partly with AI models
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://underly.app/llms.txt
    x-probed: https://underly.app
  train_ai:
    stance: prohibited
    text: LendPipe will not use Customer Content to train AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Underly
provenance_date: '2026-11-10'
provider_name: Underly
provider_slug: underly
slug: underly-ai-preferences
source_date: '2026-11-10'
source_filename: underly-ai-preferences.yml
source_heading: AI Preferences
source_page: https://underly.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Underly\naid: underly\nurl: https://underly.app/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: LendPipe will not use Customer Content to train AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Underly reads statements automatically, partly with AI models\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to reverse-engineer, scrape, or extract underlying models or data structures\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://underly.app/llms.txt\n  x-probed: https://underly.app\n"
source_yaml_url: https://artifacts.apis.io/underly/ai-preferences/underly-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Underly's own page on 2026-11-10.
synthetic: false
tags:
- Fintech
- Banking
- Data Analysis
- Lending
- Accounting
---
