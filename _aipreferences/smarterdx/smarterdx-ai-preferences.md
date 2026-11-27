---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated means (including bots, crawlers, or scripts) to access, collect, or index content from the Site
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
    llms_txt_url: null
    x-probed: https://smarterdx.com
  train_ai:
    stance: prohibited
    text: access, use, or process any content from the Site with or for the purpose of training, developing, or improving any artificial intelligence or machine learning model or capability
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SmarterDx
provenance_date: '2026-11-10'
provider_name: SmarterDx
provider_slug: smarterdx
slug: smarterdx-ai-preferences
source_date: '2026-11-10'
source_filename: smarterdx-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.smarterdx.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SmarterDx\naid: smarterdx\nurl: https://www.smarterdx.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: access, use, or process any content from the Site with or for the purpose of training, developing, or improving\n    any artificial intelligence or machine learning model or capability\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated means (including bots, crawlers, or scripts) to access, collect, or index content from\n\
  \    the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://smarterdx.com\n"
source_yaml_url: https://artifacts.apis.io/smarterdx/ai-preferences/smarterdx-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from SmarterDx's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Clinical AI
- Revenue Cycle Management
- Health Systems
- Clinical Documentation
- HIPAA
- Artificial Intelligence
---
