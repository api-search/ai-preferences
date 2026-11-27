---
api_specs:
- filename: awardcast-ai-mcp.json
  format: json
  label: AwardCast AI MCP
  slug: awardcast-ai-mcp
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardcast-ai/openapi/awardcast-ai-mcp.json
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: no scraping beyond permitted use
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
    llms_txt_url: https://awardcast.ai/llms.txt
    x-probed: https://awardcast.ai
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
name: AwardCast AI
provenance_date: '2026-11-09'
provider_name: AwardCast AI
provider_slug: awardcast-ai
slug: awardcast-ai-ai-preferences
source_date: '2026-11-09'
source_filename: awardcast-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://awardcast.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AwardCast AI\naid: awardcast-ai\nurl: https://awardcast.ai/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: no scraping beyond permitted use\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://awardcast.ai/llms.txt\n  x-probed: https://awardcast.ai\n"
source_yaml_url: https://artifacts.apis.io/awardcast-ai/ai-preferences/awardcast-ai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AwardCast AI's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Forecasting
- Government
- Contracts
- Pricing
---
