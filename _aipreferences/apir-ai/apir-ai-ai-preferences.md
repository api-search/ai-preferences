---
api_specs:
- filename: apir-ai-openapi-generated.yml
  format: yaml
  label: APIR API
  slug: apir-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apir-ai/openapi/_ae-authored/apir-ai-openapi-generated.yml
claim_count: 3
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
    stance: allowed
    text: APIR uses third-party AI models, primarily Claude by Anthropic, to provide features including SENTINEL (conversational compliance guidance)
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://apir.ai/llms.txt
    x-probed: https://apir.ai
  train_ai:
    stance: prohibited
    text: APIR does not use Customer Data to train any AI model.
  train_genai:
    stance: prohibited
    text: APIR does not use Customer Data to train any AI model.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: APIR
provenance_date: '2026-11-09'
provider_name: APIR
provider_slug: apir-ai
slug: apir-ai-ai-preferences
source_date: '2026-11-09'
source_filename: apir-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://apir.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: APIR\naid: apir-ai\nurl: https://apir.ai/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: APIR does not use Customer Data to train any AI model.\ntrain_genai:\n  stance: prohibited\n  text: APIR does not use Customer Data to train any AI model.\nai_use:\n  stance: allowed\n  text: APIR uses third-party AI models, primarily Claude by Anthropic, to provide features including SENTINEL (conversational\n    compliance guidance)\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://apir.ai/llms.txt\n  x-probed: https://apir.ai\n"
source_yaml_url: https://artifacts.apis.io/apir-ai/ai-preferences/apir-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from APIR's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Evidence
- Audit
- Security
- Blockchain
---
