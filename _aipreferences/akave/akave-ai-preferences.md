---
api_specs:
- filename: akave-buckets-api-openapi.yml
  format: yaml
  label: Akave Buckets API
  slug: akave-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akave/openapi/akave-buckets-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (vi) access the Data Storage Service via any bot, web crawler or non-human user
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
    llms_txt_url: https://akave.com/llms.txt
    x-probed: https://akave.com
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
name: Akave
provenance_date: '2026-11-09'
provider_name: Akave
provider_slug: akave
slug: akave-ai-preferences
source_date: '2026-11-09'
source_filename: akave-ai-preferences.yml
source_heading: AI Preferences
source_page: https://akave.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Akave\naid: akave\nurl: https://akave.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (vi) access the Data Storage Service via any bot, web crawler or non-human user\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://akave.com/llms.txt\n  x-probed: https://akave.com\n"
source_yaml_url: https://artifacts.apis.io/akave/ai-preferences/akave-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Akave's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Object Storage
- S3 Compatible
- Decentralized Storage
- Cloud Storage
- gRPC
- MCP
---
