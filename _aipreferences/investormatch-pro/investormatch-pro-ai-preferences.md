---
api_specs:
- filename: investormatch-pro-openapi.json
  format: json
  label: InvestorMatch.Pro API
  slug: investormatch-pro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investormatch-pro/openapi/investormatch-pro-openapi.json
- filename: investormatch-pro-api-openapi.json
  format: json
  label: InvestorMatch.Pro API API
  slug: investormatch-pro-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investormatch-pro/openapi/_original/investormatch-pro-api-openapi.json
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated tools (bots, scrapers) to access the Service without permission
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Service uses artificial intelligence to analyze pitch decks and generate investor recommendations, fit scores, and email templates.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://investormatch.pro/llms.txt
    x-probed: https://investormatch.pro
  train_ai:
    stance: conditional
    text: The commercial rights above do not by themselves authorize us or our AI providers to use Source Deck Materials to train a generalized third-party AI model.
  train_genai:
    stance: conditional
    text: The commercial rights above do not by themselves authorize us or our AI providers to use Source Deck Materials to train a generalized third-party AI model.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: investormatch-pro
provenance_date: '2026-11-09'
provider_name: investormatch-pro
provider_slug: investormatch-pro
slug: investormatch-pro-ai-preferences
source_date: '2026-11-09'
source_filename: investormatch-pro-ai-preferences.yml
source_heading: AI Preferences
source_page: https://investormatch.pro/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: investormatch-pro\naid: investormatch-pro\nurl: https://investormatch.pro/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: The commercial rights above do not by themselves authorize us or our AI providers to use Source Deck Materials\n    to train a generalized third-party AI model.\ntrain_genai:\n  stance: conditional\n  text: The commercial rights above do not by themselves authorize us or our AI providers to use Source Deck Materials\n    to train a generalized third-party AI model.\nai_use:\n  stance: allowed\n  text: The Service uses artificial intelligence to analyze pitch\
  \ decks and generate investor recommendations, fit\n    scores, and email templates.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated tools (bots, scrapers) to access the Service without permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://investormatch.pro/llms.txt\n  x-probed: https://investormatch.pro\n"
source_yaml_url: https://artifacts.apis.io/investormatch-pro/ai-preferences/investormatch-pro-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from investormatch-pro's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Fundraising
- Venture Capital
- Startups
---
