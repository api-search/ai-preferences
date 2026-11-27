---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: access the Service (or any portion of the Service) by any automated means that is unauthorized by SLG
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: The following use-based restrictions apply to all artificial intelligence features of the Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://glowforge.com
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
name: Glowforge
provenance_date: '2026-11-09'
provider_name: Glowforge
provider_slug: glowforge
slug: glowforge-ai-preferences
source_date: '2026-11-09'
source_filename: glowforge-ai-preferences.yml
source_heading: AI Preferences
source_page: https://glowforge.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Glowforge\naid: glowforge\nurl: https://glowforge.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: The following use-based restrictions apply to all artificial intelligence features of the Services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: access the Service (or any portion of the Service) by any automated means that is unauthorized by SLG\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://glowforge.com\n"
source_yaml_url: https://artifacts.apis.io/glowforge/ai-preferences/glowforge-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Glowforge's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Hardware
- Laser Cutting
- 3D Printing
- Manufacturing
- Maker
- Consumer Electronics
- IoT
---
