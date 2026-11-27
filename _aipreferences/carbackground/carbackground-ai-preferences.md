---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: engage in automated scraping or mass data extraction.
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
    llms_txt_url: https://carbackground.ai/llms.txt
    x-probed: https://carbackground.ai
  train_ai:
    stance: conditional
    text: Use the Service to train competing AI models without our written consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Car Background AI
provenance_date: '2026-11-09'
provider_name: Car Background AI
provider_slug: carbackground
slug: carbackground-ai-preferences
source_date: '2026-11-09'
source_filename: carbackground-ai-preferences.yml
source_heading: AI Preferences
source_page: https://carbackground.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Car Background AI\naid: carbackground\nurl: https://carbackground.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use the Service to train competing AI models without our written consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: engage in automated scraping or mass data extraction.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://carbackground.ai/llms.txt\n  x-probed: https://carbackground.ai\n"
source_yaml_url: https://artifacts.apis.io/carbackground/ai-preferences/carbackground-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Car Background AI's own page on 2026-11-09.
synthetic: false
tags:
- Car Photo Editing
- Bulk Editing
- Dealership Branding
- Automotive Marketplace
- License Plate Blur
- Background Generation
---
