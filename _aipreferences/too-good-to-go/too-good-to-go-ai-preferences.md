---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not use any automated systems, robots or software to extract data from the Too Good To Go Marketplace.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: included in any public or private electronic retrieval system or service, without TGTG’s prior written permission
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.toogoodtogo.com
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
name: Too Good To Go
provenance_date: '2026-11-10'
provider_name: Too Good To Go
provider_slug: too-good-to-go
slug: too-good-to-go-ai-preferences
source_date: '2026-11-10'
source_filename: too-good-to-go-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.toogoodtogo.com/en-gb/legal/terms-and-conditions-using-the-app
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Too Good To Go\naid: too-good-to-go\nurl: https://www.toogoodtogo.com/en-gb/legal/terms-and-conditions-using-the-app\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: included in any public or private electronic retrieval system or service, without TGTG’s prior written permission\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not use any automated systems, robots or software to extract data from the Too Good To Go Marketplace.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.toogoodtogo.com\n"
source_yaml_url: https://artifacts.apis.io/too-good-to-go/ai-preferences/too-good-to-go-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Too Good To Go's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Food Waste
- Surplus Food
- Marketplace
- Sustainability
- Grocery Retail
- Consumer App
- Climate Tech
- B Corporation
- Denmark
---
