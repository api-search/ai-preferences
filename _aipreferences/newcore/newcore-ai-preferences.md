---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use or launch any automated system (including without limitation, "robots" and "spiders") to access the Site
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
    x-probed: https://newcore.com
  train_ai:
    stance: prohibited
    text: Copy, distribute or modify any part of the Site without our prior written authorization (including, without limitation, developing, supporting or using software, devices, scripts, robots or any other means or processes to scrape or copy the Site)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: NewCore
provenance_date: '2026-11-10'
provider_name: NewCore
provider_slug: newcore
slug: newcore-ai-preferences
source_date: '2026-11-10'
source_filename: newcore-ai-preferences.yml
source_heading: AI Preferences
source_page: https://newcore.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: NewCore\naid: newcore\nurl: https://newcore.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Copy, distribute or modify any part of the Site without our prior written authorization (including, without\n    limitation, developing, supporting or using software, devices, scripts, robots or any other means or processes\n    to scrape or copy the Site)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use or launch any automated system (including\
  \ without limitation, \"robots\" and \"spiders\") to access the\n    Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://newcore.com\n"
source_yaml_url: https://artifacts.apis.io/newcore/ai-preferences/newcore-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from NewCore's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- Identity
- Identity and Access Management
- Authentication
- AI Agents
- Governance
- Zero Trust
---
