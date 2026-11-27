---
api_specs:
- filename: ansvar-eu-openapi-generated.yml
  format: yaml
  label: ansvar-eu API
  slug: ansvar-eu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansvar-eu/openapi/_ae-authored/ansvar-eu-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Ansvar may throttle, suspend, or terminate access where such circumvention is detected
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: The Customer is responsible for any AI inference performed in connection with Tool Calls or their results through its own MCP-compatible client software
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://ansvar.eu/llms.txt
    x-probed: https://ansvar.eu
  train_ai:
    stance: prohibited
    text: Ansvar shall not, and shall not permit any subcontractor, licensor, or third-party provider to, use the Customer's Information or customer-specific outputs to train, fine-tune, validate, or otherwise improve any machine learning, generative AI, large language model, or other inference model.
  train_genai:
    stance: prohibited
    text: Ansvar shall not, and shall not permit any subcontractor, licensor, or third-party provider to, use the Customer's Information or customer-specific outputs to train, fine-tune, validate, or otherwise improve any machine learning, generative AI, large language model, or other inference model.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ansvar-eu
provenance_date: '2026-11-09'
provider_name: ansvar-eu
provider_slug: ansvar-eu
slug: ansvar-eu-ai-preferences
source_date: '2026-11-09'
source_filename: ansvar-eu-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ansvar.eu/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ansvar-eu\naid: ansvar-eu\nurl: https://ansvar.eu/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Ansvar shall not, and shall not permit any subcontractor, licensor, or third-party provider to, use the\n    Customer's Information or customer-specific outputs to train, fine-tune, validate, or otherwise improve any\n    machine learning, generative AI, large language model, or other inference model.\ntrain_genai:\n  stance: prohibited\n  text: Ansvar shall not, and shall not permit any subcontractor, licensor, or third-party provider to, use the\n    Customer's Information or customer-specific\
  \ outputs to train, fine-tune, validate, or otherwise improve any\n    machine learning, generative AI, large language model, or other inference model.\nai_use:\n  stance: conditional\n  text: The Customer is responsible for any AI inference performed in connection with Tool Calls or their results\n    through its own MCP-compatible client software\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Ansvar may throttle, suspend, or terminate access where such circumvention is detected\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://ansvar.eu/llms.txt\n  x-probed: https://ansvar.eu\n"
source_yaml_url: https://artifacts.apis.io/ansvar-eu/ai-preferences/ansvar-eu-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from ansvar-eu's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Compliance
- Legal
- Security
- Data
---
