---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: The AI Features may include functionality enabling those AI Features to autonomously or semi-autonomously perform actions, interact with the Platform or other Offerings or with your systems or systems of third parties
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Platform and Offerings may include features and functionality provided through the use of artificial intelligence and other machine learning technology (“AI Features”).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://yourcounterpart.com
  train_ai:
    stance: prohibited
    text: You will not use any Output (or any AI Features) to develop, train, or improve other artificial intelligence models provided.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Yourcounterpart
provenance_date: '2026-11-10'
provider_name: Yourcounterpart
provider_slug: yourcounterpart
slug: yourcounterpart-ai-preferences
source_date: '2026-11-10'
source_filename: yourcounterpart-ai-preferences.yml
source_heading: AI Preferences
source_page: https://yourcounterpart.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Yourcounterpart\naid: yourcounterpart\nurl: https://yourcounterpart.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You will not use any Output (or any AI Features) to develop, train, or improve other artificial intelligence\n    models provided.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Platform and Offerings may include features and functionality provided through the use of artificial\n    intelligence and other machine learning technology (“AI Features”).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n \
  \ stance: conditional\n  text: The AI Features may include functionality enabling those AI Features to autonomously or semi-autonomously\n    perform actions, interact with the Platform or other Offerings or with your systems or systems of third parties\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://yourcounterpart.com\n"
source_yaml_url: https://artifacts.apis.io/yourcounterpart/ai-preferences/yourcounterpart-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Yourcounterpart's own page on 2026-11-10.
synthetic: false
tags:
- Insurance
- Insurtech
- Management Liability
- Professional Liability
- Underwriting
- Quote and Bind
- Small Business
- API Partner
- Brokerage
- Financial Services
---
