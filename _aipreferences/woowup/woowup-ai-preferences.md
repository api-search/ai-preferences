---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: utilizar cualquier tecnología, proceso o método de acceso a WoowUp que tenga la intención o finalidad de recuperar, indexar y/o extraer cualquier información de WoowUp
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
    x-probed: https://www.woowup.com
  train_ai:
    stance: conditional
    text: aplicarla a mejorar o desarrollar capacidades de inteligencia artificial
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: WoowUp
provenance_date: '2026-11-10'
provider_name: WoowUp
provider_slug: woowup
slug: woowup-ai-preferences
source_date: '2026-11-10'
source_filename: woowup-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.woowup.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: WoowUp\naid: woowup\nurl: https://www.woowup.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: aplicarla a mejorar o desarrollar capacidades de inteligencia artificial\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: utilizar cualquier tecnología, proceso o método de acceso a WoowUp que tenga la intención o finalidad de\n    recuperar, indexar y/o extraer cualquier información de WoowUp\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.woowup.com\n"
source_yaml_url: https://artifacts.apis.io/woowup/ai-preferences/woowup-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from WoowUp's own page on 2026-11-10.
synthetic: false
tags:
- Company
- CRM
- Loyalty
- Customer Data
- Marketing Automation
- Retail
- E-Commerce
- Push Notifications
- Loyalty & Incentives
---
