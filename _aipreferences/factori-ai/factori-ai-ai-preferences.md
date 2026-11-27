---
api_specs:
- filename: factori-ai-people-api-openapi.yml
  format: yaml
  label: Factori People API
  slug: factori-ai-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factori-ai/openapi/factori-ai-people-api-openapi.yml
- filename: factori-ai-poi-api-openapi.yml
  format: yaml
  label: Factori Poi API
  slug: factori-ai-poi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factori-ai/openapi/factori-ai-poi-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Reverse engineer, scrape, or attempt to extract underlying source datasets.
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
    llms_txt_url: https://factori.ai/llms.txt
    x-probed: https://factori.ai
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
name: Factori
provenance_date: '2026-11-09'
provider_name: Factori
provider_slug: factori-ai
slug: factori-ai-ai-preferences
source_date: '2026-11-09'
source_filename: factori-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://factori.ai/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Factori\naid: factori-ai\nurl: https://factori.ai/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Reverse engineer, scrape, or attempt to extract underlying source datasets.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://factori.ai/llms.txt\n  x-probed: https://factori.ai\n"
source_yaml_url: https://artifacts.apis.io/factori-ai/ai-preferences/factori-ai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Factori's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Real-World Data
- Forecasting
- Enterprise
- Analytics
---
