---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Introduces software or automated agents or scripts to the Services so as to produce multiple accounts, generate automated searches, requests and queries, or to strip, scrape, deep link, or mine Content from the Services
  agent_onboarding:
    stance: prohibited
    text: Introduces software or automated agents or scripts to the Services so as to produce multiple accounts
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
    x-probed: https://guild.com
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
name: Guild
provenance_date: '2026-11-09'
provider_name: Guild
provider_slug: guild
slug: guild-ai-preferences
source_date: '2026-11-09'
source_filename: guild-ai-preferences.yml
source_heading: AI Preferences
source_page: https://guild.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Guild\naid: guild\nurl: https://guild.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Introduces software or automated agents or scripts to the Services so as to produce multiple accounts\nagent_actions:\n  stance: prohibited\n  text: Introduces software or automated agents or scripts to the Services so as to produce multiple accounts, generate\n    automated searches, requests and queries, or to strip, scrape, deep link, or mine\
  \ Content from the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://guild.com\n"
source_yaml_url: https://artifacts.apis.io/guild/ai-preferences/guild-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Guild's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cloud
- Education
- Workforce Development
- Employee Benefits
- Upskilling
- Career Mobility
- Learning and Development
- Human Resources
- Software-as-a-Service
---
