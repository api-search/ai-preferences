---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Any action performed through a connected agent or with one of your API keys is deemed an action of the account holder
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: 'Payments are never taken through an agent or the API: any purchase is completed by you in your browser, on our standard secure checkout.'
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.adminlanding.com/llms.txt
    x-probed: https://adminlanding.com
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
name: AdminLanding
provenance_date: '2026-11-09'
provider_name: AdminLanding
provider_slug: adminlanding-com
slug: adminlanding-com-ai-preferences
source_date: '2026-11-09'
source_filename: adminlanding-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.adminlanding.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AdminLanding\naid: adminlanding-com\nurl: https://www.adminlanding.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Any action performed through a connected agent or with one of your API keys is deemed an action of the account\n    holder\nagent_purchases:\n  stance: prohibited\n  text: 'Payments are never taken through an agent or the API: any purchase is completed by you in your browser,\n\
  \    on our standard secure checkout.'\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.adminlanding.com/llms.txt\n  x-probed: https://adminlanding.com\n"
source_yaml_url: https://artifacts.apis.io/adminlanding-com/ai-preferences/adminlanding-com-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from AdminLanding's own page on 2026-11-09.
synthetic: false
tags:
- Software-as-a-Service
- French Administration
- Real Estate
- Tax
---
