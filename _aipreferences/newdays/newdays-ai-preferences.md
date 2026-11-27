---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, search, or otherwise use any portion of the Service through the use of any engine, software, tool, agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software or search agents provided by Newdays.ai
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
    x-probed: https://newdays.ai
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: allowed
    text: including for the purposes of training, tuning, and otherwise creating, developing, and improving artificial intelligence and machine learning models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: NewDays
provenance_date: '2026-11-10'
provider_name: NewDays
provider_slug: newdays
slug: newdays-ai-preferences
source_date: '2026-11-10'
source_filename: newdays-ai-preferences.yml
source_heading: AI Preferences
source_page: https://app.newdays.ai/legal/terms-of-use?back=false
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: NewDays\naid: newdays\nurl: https://app.newdays.ai/legal/terms-of-use?back=false\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: allowed\n  text: including for the purposes of training, tuning, and otherwise creating, developing, and improving artificial\n    intelligence and machine learning models\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access, search, or otherwise use any portion of the Service through the use of any engine, software, tool,\n    agent, device,\
  \ or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software\n    or search agents provided by Newdays.ai\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://newdays.ai\n"
source_yaml_url: https://artifacts.apis.io/newdays/ai-preferences/newdays-ai-preferences.yml
stated_fields:
- train_genai
- agent_actions
summary_line: 2 quoted statements, read from NewDays's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Health
- Cognitive Health
- Dementia
- Telehealth
- Digital Therapeutics
- Artificial Intelligence
- Medicare
---
