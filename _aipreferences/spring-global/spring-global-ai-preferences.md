---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    x-probed: https://springglobal.com
  train_ai:
    stance: conditional
    text: Spring Global will not use your Client Data to train AI models without your explicit written consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Spring Global
provenance_date: '2026-11-10'
provider_name: Spring Global
provider_slug: spring-global
slug: spring-global-ai-preferences
source_date: '2026-11-10'
source_filename: spring-global-ai-preferences.yml
source_heading: AI Preferences
source_page: https://springglobal.com/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Spring Global\naid: spring-global\nurl: https://springglobal.com/terms-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Spring Global will not use your Client Data to train AI models without your explicit written consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://springglobal.com\n"
source_yaml_url: https://artifacts.apis.io/spring-global/ai-preferences/spring-global-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Spring Global's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Software-as-a-Service
- Consumer Packaged Goods
- Retail Execution
- Field Workforce
- Merchandising
- Artificial Intelligence
---
