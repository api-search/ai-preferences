---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, search, or otherwise use any portion of the Service through the use of any engine, software, tool, agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software or search agents provided by MakersHub;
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
    llms_txt_url: https://makershub.com/llms.txt
    x-probed: https://makershub.com
  train_ai:
    stance: conditional
    text: If you upload Bills to the Service, you hereby grant MakersHub the right to use the data, content, and information derived from Bills to provide and improve Service, including to train our algorithms internally through machine learning techniques.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Makershub
provenance_date: '2026-11-10'
provider_name: Makershub
provider_slug: makershub
slug: makershub-ai-preferences
source_date: '2026-11-10'
source_filename: makershub-ai-preferences.yml
source_heading: AI Preferences
source_page: https://makershub.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Makershub\naid: makershub\nurl: https://makershub.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: If you upload Bills to the Service, you hereby grant MakersHub the right to use the data, content, and information\n    derived from Bills to provide and improve Service, including to train our algorithms internally through machine\n    learning techniques.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access, search, or otherwise use any\
  \ portion of the Service through the use of any engine, software, tool,\n    agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software\n    or search agents provided by MakersHub;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://makershub.com/llms.txt\n  x-probed: https://makershub.com\n"
source_yaml_url: https://artifacts.apis.io/makershub/ai-preferences/makershub-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Makershub's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Accounts Payable
- AP Automation
- Invoice Processing
- Accounting
- Payments
- Financial Operations
- Construction
---
