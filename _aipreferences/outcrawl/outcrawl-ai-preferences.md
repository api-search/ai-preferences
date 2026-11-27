---
api_specs:
- filename: outcrawl-scrape-api-openapi.yml
  format: yaml
  label: Outcrawl Scrape API
  slug: outcrawl-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outcrawl/openapi/outcrawl-scrape-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: An agent is your agent. A task you submit runs on your account and your credit balance, and what it does while carrying out that task is treated as something you did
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
    content_signals: true
    llms_txt_url: https://outcrawl.ai/llms.txt
    x-probed: https://outcrawl.ai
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
name: Outcrawl
provenance_date: '2026-11-10'
provider_name: Outcrawl
provider_slug: outcrawl
slug: outcrawl-ai-preferences
source_date: '2026-11-10'
source_filename: outcrawl-ai-preferences.yml
source_heading: AI Preferences
source_page: https://outcrawl.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Outcrawl\naid: outcrawl\nurl: https://outcrawl.ai/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: An agent is your agent. A task you submit runs on your account and your credit balance, and what it does\n    while carrying out that task is treated as something you did\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://outcrawl.ai/llms.txt\n  x-probed: https://outcrawl.ai\n"
source_yaml_url: https://artifacts.apis.io/outcrawl/ai-preferences/outcrawl-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Outcrawl's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Web Infrastructure
- Data Extraction
- Automation
---
