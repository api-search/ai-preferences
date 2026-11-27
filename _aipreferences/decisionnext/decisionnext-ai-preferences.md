---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: will not access the Site through automated or non-human means, whether through a bot, script, or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://decisionnext.com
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
name: DecisionNext
provenance_date: '2026-11-09'
provider_name: DecisionNext
provider_slug: decisionnext
slug: decisionnext-ai-preferences
source_date: '2026-11-09'
source_filename: decisionnext-ai-preferences.yml
source_heading: AI Preferences
source_page: https://decisionnext.com/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DecisionNext\naid: decisionnext\nurl: https://decisionnext.com/terms-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n  text: will not access the Site through automated or non-human means, whether through a bot, script, or otherwise\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals:\
  \ null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://decisionnext.com\n"
source_yaml_url: https://artifacts.apis.io/decisionnext/ai-preferences/decisionnext-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from DecisionNext's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Analytics
- Artificial Intelligence
- Machine Learning
- Forecasting
- Commodities
- Agriculture
- Food and Beverage
- Mining and Natural Resources
- Supply Chain
- Procurement
- Pricing
- Risk Management
- Decision Support
- Software-as-a-Service
---
