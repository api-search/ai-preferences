---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated systems to access the service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: The AI assistant is designed solely for goal-setting conversations.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://aimyear.com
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
name: AimYear
provenance_date: '2026-11-09'
provider_name: AimYear
provider_slug: aimyear-com
slug: aimyear-com-ai-preferences
source_date: '2026-11-09'
source_filename: aimyear-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aimyear.com/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AimYear\naid: aimyear-com\nurl: https://aimyear.com/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: The AI assistant is designed solely for goal-setting conversations.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated systems to access the service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aimyear.com\n"
source_yaml_url: https://artifacts.apis.io/aimyear-com/ai-preferences/aimyear-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from AimYear's own page on 2026-11-09.
synthetic: false
tags:
- Productivity
- Artificial Intelligence
- Goal Tracking
- Startups
- Free Tier
---
