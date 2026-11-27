---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Connecting a third-party AI assistant to the Service is optional and entirely at your election.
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
    x-probed: https://creditpolicy.ai
  train_ai:
    stance: conditional
    text: use the Service or any Output to build, train, fine-tune, evaluate or improve any machine learning model, dataset, index or product that competes with the Service
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CreditPolicy.ai
provenance_date: '2026-11-09'
provider_name: CreditPolicy.ai
provider_slug: creditpolicy-ai
slug: creditpolicy-ai-ai-preferences
source_date: '2026-11-09'
source_filename: creditpolicy-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://creditpolicy.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CreditPolicy.ai\naid: creditpolicy-ai\nurl: https://creditpolicy.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use the Service or any Output to build, train, fine-tune, evaluate or improve any machine learning model,\n    dataset, index or product that competes with the Service\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Connecting a third-party AI assistant to the Service is optional and entirely at your election.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://creditpolicy.ai\n"
source_yaml_url: https://artifacts.apis.io/creditpolicy-ai/ai-preferences/creditpolicy-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from CreditPolicy.ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Credit Policy
- Lending
- Mortgage Brokers
- MCP
- Financial Services
- Australia
---
