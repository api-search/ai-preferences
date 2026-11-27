---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or launch any automated system, including “robots,” “spiders,” or “offline readers,” to access Raisin .com
  agent_onboarding:
    stance: prohibited
    text: enroll in the Service by automated means or under false or fraudulent pretenses or create or use a false identity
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
    x-probed: https://www.raisin.com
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
name: Raisin
provenance_date: '2026-11-10'
provider_name: Raisin
provider_slug: raisin
slug: raisin-ai-preferences
source_date: '2026-11-10'
source_filename: raisin-ai-preferences.yml
source_heading: AI Preferences
source_page: https://assets-us.raisin.com/en-us/raisin_terms_of_service_cash_account.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Raisin\naid: raisin\nurl: https://assets-us.raisin.com/en-us/raisin_terms_of_service_cash_account.pdf\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: enroll in the Service by automated means or under false or fraudulent pretenses or create or use a false\n    identity\nagent_actions:\n  stance: prohibited\n  text: use or launch any automated system, including “robots,” “spiders,” or “offline readers,” to access Raisin\n    .com\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.raisin.com\n"
source_yaml_url: https://artifacts.apis.io/raisin/ai-preferences/raisin-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Raisin's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Savings
- Deposits
- Banking
- Marketplace
- Banking as a Service
- Wealth
---
