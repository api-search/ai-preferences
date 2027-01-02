---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: submit forms in bulk, probe for weaknesses or put an unreasonable load on the Service, and we may limit or block any access that does.
  agent_onboarding:
    stance: conditional
    text: Automated clients may not sign in except for the account's own user
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Search engines and AI assistants are welcome to read our public pages at a reasonable rate and as robots.txt allows
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://aidata.broker/llms.txt
    x-probed: https://aidata.broker
  train_ai:
    stance: allowed
    text: including to train AI models on them and to cite them.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: null
name: AIData.Broker market data API
provenance_date: '2026-12-06'
provider_name: AIData.Broker
provider_slug: aidata-broker
slug: aidata-broker-ai-preferences
source_date: '2026-12-06'
source_filename: aidata-broker-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aidata.broker/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AIData.Broker market data API\naid: aidata-broker\nurl: https://aidata.broker/legal/terms\nsource_date: '2026-12-06'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-12-06'\n  tool: manual re-read of the live page (provider correction request 2026-12-05)\ntrain_ai:\n  stance: allowed\n  text: including to train AI models on them and to cite them.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Search engines and AI assistants are welcome to read our public pages at a reasonable rate and as robots.txt\n    allows\nagent_onboarding:\n  stance: conditional\n  text: Automated clients may not sign in except for the account's own user\nagent_actions:\n  stance: conditional\n  text: submit forms in bulk,\
  \ probe for weaknesses or put an unreasonable load on the Service, and we may limit\n    or block any access that does.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aidata.broker/llms.txt\n  x-probed: https://aidata.broker\n"
source_yaml_url: https://artifacts.apis.io/aidata-broker/ai-preferences/aidata-broker-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from AIData.Broker market data API's own page on 2026-12-06.
synthetic: false
tags:
- Company
- Data Marketplace
- AI Training
- Pricing
- Buyers
---
