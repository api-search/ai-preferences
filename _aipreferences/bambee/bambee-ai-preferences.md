---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (b) use any automated systems including “robots” and “spiders”;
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
    x-probed: https://www.bambee.com
  train_ai:
    stance: conditional
    text: Your aggregated data may be used in large language models and other artificial intelligence applications at Our discretion
  train_genai:
    stance: conditional
    text: Your aggregated data may be used in large language models and other artificial intelligence applications at Our discretion
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bambee
provenance_date: '2026-11-09'
provider_name: Bambee
provider_slug: bambee
slug: bambee-ai-preferences
source_date: '2026-11-09'
source_filename: bambee-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bambee.com/legal/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bambee\naid: bambee\nurl: https://www.bambee.com/legal/tos/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Your aggregated data may be used in large language models and other artificial intelligence applications\n    at Our discretion\ntrain_genai:\n  stance: conditional\n  text: Your aggregated data may be used in large language models and other artificial intelligence applications\n    at Our discretion\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (b) use any automated\
  \ systems including “robots” and “spiders”;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.bambee.com\n"
source_yaml_url: https://artifacts.apis.io/bambee/ai-preferences/bambee-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Bambee's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Human Resources
- Payroll
- HR Compliance
- Small Business
- Fintech
---
