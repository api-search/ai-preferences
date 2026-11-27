---
api_specs:
- filename: blumify-io-openapi-generated.yml
  format: yaml
  label: blumify-io API
  slug: blumify-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blumify-io/openapi/_ae-authored/blumify-io-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Do not copy the site or its data in bulk with scripts, except through the API with your own token
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: AI apps such as Claude can use your account through our MCP server once you connect them
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://blumify.io/llms.txt
    x-probed: https://blumify.io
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
name: blumify-io
provenance_date: '2026-11-09'
provider_name: blumify-io
provider_slug: blumify-io
slug: blumify-io-ai-preferences
source_date: '2026-11-09'
source_filename: blumify-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://blumify.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: blumify-io\naid: blumify-io\nurl: https://blumify.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: AI apps such as Claude can use your account through our MCP server once you connect them\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Do not copy the site or its data in bulk with scripts, except through the API with your own token\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://blumify.io/llms.txt\n  x-probed: https://blumify.io\n"
source_yaml_url: https://artifacts.apis.io/blumify-io/ai-preferences/blumify-io-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from blumify-io's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Finance
- Transcription
- Data
- Analytics
---
