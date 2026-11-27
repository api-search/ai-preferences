---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Extract data or content automatically (scraping) outside the MCP connector and the channels we document.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: When you connect an AI tool, the content that tool reads and writes in your projects goes through its provider, under its terms and privacy policy.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://bitacora.live
  train_ai:
    stance: prohibited
    text: We do not use your content to train artificial intelligence models, or for advertising, and we do not sell it.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bitácora
provenance_date: '2026-11-09'
provider_name: Bitácora
provider_slug: bitacora-live
slug: bitacora-live-ai-preferences
source_date: '2026-11-09'
source_filename: bitacora-live-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bitacora.live/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bitácora\naid: bitacora-live\nurl: https://bitacora.live/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your content to train artificial intelligence models, or for advertising, and we do not sell\n    it.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: When you connect an AI tool, the content that tool reads and writes in your projects goes through its provider,\n    under its terms and privacy policy.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Extract data or content\
  \ automatically (scraping) outside the MCP connector and the channels we document.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://bitacora.live\n"
source_yaml_url: https://artifacts.apis.io/bitacora-live/ai-preferences/bitacora-live-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Bitácora's own page on 2026-11-09.
synthetic: false
tags:
- Design
- Collaboration
- UI/UX
- Software-as-a-Service
- Free Tier
---
