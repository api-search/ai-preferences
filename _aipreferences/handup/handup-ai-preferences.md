---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use manual or automated software, devices, or other processes to “crawl” or “spider” any page of the HandUp Website
  agent_onboarding:
    stance: prohibited
    text: create user accounts by automated means or under false or fraudulent pretenses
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
    x-probed: https://handup.org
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
name: HandUp
provenance_date: '2026-11-09'
provider_name: HandUp
provider_slug: handup
slug: handup-ai-preferences
source_date: '2026-11-09'
source_filename: handup-ai-preferences.yml
source_heading: AI Preferences
source_page: https://handup.org/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: HandUp\naid: handup\nurl: https://handup.org/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: create user accounts by automated means or under false or fraudulent pretenses\nagent_actions:\n  stance: prohibited\n  text: use manual or automated software, devices, or other processes to “crawl” or “spider” any page of the HandUp\n    Website\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://handup.org\n"
source_yaml_url: https://artifacts.apis.io/handup/ai-preferences/handup-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from HandUp's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Crowdfunding
- Non-Profit
- Donations
- Philanthropy
- Fundraising
- Homelessness
- Poverty
- Social Impact
---
