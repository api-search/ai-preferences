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
    llms_txt_url: https://www.ribbon.ai/llms.txt
    x-probed: https://www.ribbon.ai
  train_ai:
    stance: allowed
    text: you grant Ribbon a non-exclusive, royalty-free, worldwide license to use, reproduce, modify, and distribute your User Content for the purpose of providing and improving the Services, including training our AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ribbon
provenance_date: '2026-11-10'
provider_name: Ribbon
provider_slug: ribbon
slug: ribbon-ai-preferences
source_date: '2026-11-10'
source_filename: ribbon-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ribbon.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ribbon\naid: ribbon\nurl: https://www.ribbon.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: you grant Ribbon a non-exclusive, royalty-free, worldwide license to use, reproduce, modify, and distribute\n    your User Content for the purpose of providing and improving the Services, including training our AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.ribbon.ai/llms.txt\n  x-probed: https://www.ribbon.ai\n"
source_yaml_url: https://artifacts.apis.io/ribbon/ai-preferences/ribbon-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Ribbon's own page on 2026-11-10.
synthetic: false
tags:
- Fintech
- Payments
- Automation
- Banking
---
