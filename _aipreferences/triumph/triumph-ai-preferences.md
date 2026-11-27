---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you shall not engage in any automated use of the Platform
  agent_onboarding:
    stance: prohibited
    text: such as using creating user accounts by automated means
  agent_purchases:
    stance: prohibited
    text: using any buying or purchasing agent to make purchases from or through the Platform
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.triumphlabs.com
  train_ai:
    stance: allowed
    text: you agree that we may process your User Data to create aggregated and/or de-identified data sets used to improve the Platform, including to use such data for algorithm development, machine learning
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Triumph
provenance_date: '2026-11-10'
provider_name: Triumph
provider_slug: triumph
slug: triumph-ai-preferences
source_date: '2026-11-10'
source_filename: triumph-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.triumpharcade.com/terms-of-use-triumph-arcade
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Triumph\naid: triumph\nurl: https://docs.triumpharcade.com/terms-of-use-triumph-arcade\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: you agree that we may process your User Data to create aggregated and/or de-identified data sets used to\n    improve the Platform, including to use such data for algorithm development, machine learning\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: such as using creating user accounts by automated means\nagent_actions:\n  stance: prohibited\n \
  \ text: you shall not engage in any automated use of the Platform\nagent_purchases:\n  stance: prohibited\n  text: using any buying or purchasing agent to make purchases from or through the Platform\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.triumphlabs.com\n"
source_yaml_url: https://artifacts.apis.io/triumph/ai-preferences/triumph-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Triumph's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Gaming
- Real-Money Gaming
- Tournaments
- Mobile Games
- SDK
- Payments
- Collectibles
---
