---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempting to reverse-engineer, scrape, or disrupt our systems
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
    llms_txt_url: https://aireiter.com/llms.txt
    x-probed: https://aireiter.com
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
name: AIReiter
provenance_date: '2026-11-09'
provider_name: AIReiter
provider_slug: aireiter-com
slug: aireiter-com-ai-preferences
source_date: '2026-11-09'
source_filename: aireiter-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aireiter.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AIReiter\naid: aireiter-com\nurl: https://aireiter.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempting to reverse-engineer, scrape, or disrupt our systems\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://aireiter.com/llms.txt\n  x-probed: https://aireiter.com\n"
source_yaml_url: https://artifacts.apis.io/aireiter-com/ai-preferences/aireiter-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AIReiter's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Multi-Modal
- Generation
- OpenAI-Compatible
- Credit Pricing
---
