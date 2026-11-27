---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using or attempting to use any engine, software, tool, agent or other automated device or mechanism (including, without limitation, browsers, spiders, robots, avatars or intelligent agents) to navigate or search the Platform other than the search engine and search agents provided on the Platform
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
    x-probed: https://paycargo.com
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
name: PayCargo
provenance_date: '2026-11-10'
provider_name: PayCargo
provider_slug: paycargo-llc
slug: paycargo-llc-ai-preferences
source_date: '2026-11-10'
source_filename: paycargo-llc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://paycargo.com/platform-terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PayCargo\naid: paycargo-llc\nurl: https://paycargo.com/platform-terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using or attempting to use any engine, software, tool, agent or other automated device or mechanism (including,\n    without limitation, browsers, spiders, robots, avatars or intelligent agents) to navigate or search the Platform\n    other than the search\
  \ engine and search agents provided on the Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://paycargo.com\n"
source_yaml_url: https://artifacts.apis.io/paycargo-llc/ai-preferences/paycargo-llc-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from PayCargo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Payments
- Freight
- Logistics
- Supply Chain
- Fintech
- Accounts Payable
- Shipping
---
