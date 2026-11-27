---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape it or transmit harmful code
  agent_onboarding:
    stance: prohibited
    text: there is no public sign-up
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
    llms_txt_url: null
    x-probed: https://maicall.ai
  train_ai:
    stance: prohibited
    text: use it or its output to build or train competing products or AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MaiCall
provenance_date: '2026-11-10'
provider_name: MaiCall
provider_slug: maicall
slug: maicall-ai-preferences
source_date: '2026-11-10'
source_filename: maicall-ai-preferences.yml
source_heading: AI Preferences
source_page: https://maicall.ai/terms-condition
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MaiCall\naid: maicall\nurl: https://maicall.ai/terms-condition\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use it or its output to build or train competing products or AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: there is no public sign-up\nagent_actions:\n  stance: prohibited\n  text: scrape it or transmit harmful code\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://maicall.ai\n"
source_yaml_url: https://artifacts.apis.io/maicall/ai-preferences/maicall-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from MaiCall's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Debt Collection
- Collection
- Voice AI
- Conversational AI
- Fintech
- Payments
---
