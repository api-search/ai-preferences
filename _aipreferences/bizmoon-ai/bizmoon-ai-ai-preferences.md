---
api_specs:
- filename: bizmoon-ai-read-api-openapi.yml
  format: yaml
  label: Bizmoon Read API
  slug: bizmoon-ai-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizmoon-ai/openapi/bizmoon-ai-read-api-openapi.yml
- filename: bizmoon-ai-write-api-openapi.yml
  format: yaml
  label: Bizmoon Write API
  slug: bizmoon-ai-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizmoon-ai/openapi/bizmoon-ai-write-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are responsible for what any assistant or program does with your key, including records it creates, changes, or deletes.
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
    content_signals: true
    llms_txt_url: https://bizmoon.ai/llms.txt
    x-probed: https://bizmoon.ai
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
name: Bizmoon
provenance_date: '2026-11-09'
provider_name: Bizmoon
provider_slug: bizmoon-ai
slug: bizmoon-ai-ai-preferences
source_date: '2026-11-09'
source_filename: bizmoon-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bizmoon.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bizmoon\naid: bizmoon-ai\nurl: https://bizmoon.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You are responsible for what any assistant or program does with your key, including records it creates,\n    changes, or deletes.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://bizmoon.ai/llms.txt\n\
  \  x-probed: https://bizmoon.ai\n"
source_yaml_url: https://artifacts.apis.io/bizmoon-ai/ai-preferences/bizmoon-ai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Bizmoon's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Compliance
- Grants
- Small Business
---
