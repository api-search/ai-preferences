---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: navigate or search the Site or Services with any tool, software, agent, engine or other means (including bots, avatars, intelligent agents, or spiders)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: User data input into AI services is used temporarily to generate a response.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.northstarmoney.com
  train_ai:
    stance: prohibited
    text: We are not training or fine-tuning any large language model using this data
  train_genai:
    stance: prohibited
    text: We are not training or fine-tuning any large language model using this data
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Northstar
provenance_date: '2026-11-10'
provider_name: Northstar
provider_slug: northstar
slug: northstar-ai-preferences
source_date: '2026-11-10'
source_filename: northstar-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.northstarmoney.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Northstar\naid: northstar\nurl: https://www.northstarmoney.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We are not training or fine-tuning any large language model using this data\ntrain_genai:\n  stance: prohibited\n  text: We are not training or fine-tuning any large language model using this data\nai_use:\n  stance: conditional\n  text: User data input into AI services is used temporarily to generate a response.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: navigate or search the Site or Services with any tool, software,\
  \ agent, engine or other means (including\n    bots, avatars, intelligent agents, or spiders)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.northstarmoney.com\n"
source_yaml_url: https://artifacts.apis.io/northstar/ai-preferences/northstar-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Northstar's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Financial Wellness
- Employee Benefits
- Personal Finance
- Compensation
- Human Resources
---
