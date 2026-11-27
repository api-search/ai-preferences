---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Customer’s use of any LLM (and related Output) is governed by the applicable terms and conditions between Customer and such LLM Provider.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.atolio.com
  train_ai:
    stance: prohibited
    text: to use the Customer Data solely for the purpose of providing the Services to Customer
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Atolio
provenance_date: '2026-11-09'
provider_name: Atolio
provider_slug: atolio
slug: atolio-ai-preferences
source_date: '2026-11-09'
source_filename: atolio-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.atolio.com/msa
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Atolio\naid: atolio\nurl: https://www.atolio.com/msa\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: to use the Customer Data solely for the purpose of providing the Services to Customer\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Customer’s use of any LLM (and related Output) is governed by the applicable terms and conditions between\n    Customer and such LLM Provider.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.atolio.com\n"
source_yaml_url: https://artifacts.apis.io/atolio/ai-preferences/atolio-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Atolio's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Enterprise Search
- Data Security
- Integration
- Software-as-a-Service
---
