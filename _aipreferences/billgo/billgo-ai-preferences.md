---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or monitor any material or information on any BillGO system using any robot, spider, scraper, or other automated means
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: We may make available an artificial-intelligence assistant or agent
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://billgo.com
  train_ai:
    stance: allowed
    text: we may use data relating to your use of the Services and the AI Assistant, including the content of your interactions with it, to provide, operate, develop, train, and improve the AI Assistant, our artificial-intelligence and machine-learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BillGO
provenance_date: '2026-11-09'
provider_name: BillGO
provider_slug: billgo
slug: billgo-ai-preferences
source_date: '2026-11-09'
source_filename: billgo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://billgo.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BillGO\naid: billgo\nurl: https://billgo.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: we may use data relating to your use of the Services and the AI Assistant, including the content of your\n    interactions with it, to provide, operate, develop, train, and improve the AI Assistant, our artificial-intelligence\n    and machine-learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: We may make available an artificial-intelligence assistant or agent\nagent_onboarding:\n  stance: unstated\n  text:\
  \ null\nagent_actions:\n  stance: prohibited\n  text: access or monitor any material or information on any BillGO system using any robot, spider, scraper, or\n    other automated means\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://billgo.com\n"
source_yaml_url: https://artifacts.apis.io/billgo/ai-preferences/billgo-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from BillGO's own page on 2026-11-09.
synthetic: false
tags:
- Payments
- Bill Pay
- Financial Services
- Banking
- ACH
- Virtual Cards
- Fintech
- GraphQL
---
