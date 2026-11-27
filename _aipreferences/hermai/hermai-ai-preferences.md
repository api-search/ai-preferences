---
api_specs:
- filename: hermai-api-openapi.json
  format: json
  label: Hermai Agent-Native API API
  slug: hermai-agent-native-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hermai/openapi/_original/hermai-api-openapi.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: target sites whose terms expressly prohibit automated fetching where you don't have permission.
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
    llms_txt_url: https://hermai.ai/llms.txt
    x-probed: https://hermai.ai
  train_ai:
    stance: prohibited
    text: We do not train models on customer inputs or outputs.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Hermai Brand API
provenance_date: '2026-11-09'
provider_name: Hermai Brand API
provider_slug: hermai
slug: hermai-ai-preferences
source_date: '2026-11-09'
source_filename: hermai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://hermai.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hermai Brand API\naid: hermai\nurl: https://hermai.ai/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not train models on customer inputs or outputs.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: target sites whose terms expressly prohibit automated fetching where you don't have permission.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://hermai.ai/llms.txt\n  x-probed: https://hermai.ai\n"
source_yaml_url: https://artifacts.apis.io/hermai/ai-preferences/hermai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Hermai Brand API's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Branding
- Marketing
- Software-as-a-Service
---
