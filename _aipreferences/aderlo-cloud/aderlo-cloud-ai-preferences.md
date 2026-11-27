---
api_specs:
- filename: aderlo-cloud-api-openapi.json
  format: json
  label: Aderlo Cloud public API API
  slug: aderlo-cloud-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aderlo-cloud/openapi/_original/aderlo-cloud-api-openapi.json
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: All operations performed via the Client's API key or MCP token are treated as operations performed by the Client.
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
    llms_txt_url: https://aderlo.cloud/llms.txt
    x-probed: https://aderlo.cloud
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
name: Aderlo Cloud
provenance_date: '2026-11-09'
provider_name: Aderlo Cloud
provider_slug: aderlo-cloud
slug: aderlo-cloud-ai-preferences
source_date: '2026-11-09'
source_filename: aderlo-cloud-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aderlo.cloud/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aderlo Cloud\naid: aderlo-cloud\nurl: https://aderlo.cloud/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: All operations performed via the Client's API key or MCP token are treated as operations performed by the\n    Client.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://aderlo.cloud/llms.txt\n\
  \  x-probed: https://aderlo.cloud\n"
source_yaml_url: https://artifacts.apis.io/aderlo-cloud/ai-preferences/aderlo-cloud-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Aderlo Cloud's own page on 2026-11-09.
synthetic: false
tags:
- Hosting
- WooCommerce
- WordPress
- EU
- Managed
- Cloud
---
