---
api_specs:
- filename: distillmarkets-com-openapi-generated.yml
  format: yaml
  label: distillmarkets-com API
  slug: distillmarkets-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distillmarkets-com/openapi/_ae-authored/distillmarkets-com-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: access the service programmatically through the API and MCP server using your own keys, including by automated agents acting on your behalf.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You may reach the service through AI assistants and agent tools, such as Claude or ChatGPT, that call our API or MCP server for you.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.distillmarkets.com/llms.txt
    x-probed: https://distillmarkets.com
  train_ai:
    stance: conditional
    text: use the service, API, or exports to build or train a competing dataset or product;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: distillmarkets-com
provenance_date: '2026-11-09'
provider_name: distillmarkets-com
provider_slug: distillmarkets-com
slug: distillmarkets-com-ai-preferences
source_date: '2026-11-09'
source_filename: distillmarkets-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.distillmarkets.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: distillmarkets-com\naid: distillmarkets-com\nurl: https://www.distillmarkets.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use the service, API, or exports to build or train a competing dataset or product;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You may reach the service through AI assistants and agent tools, such as Claude or ChatGPT, that call our\n    API or MCP server for you.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: access the service programmatically through the\
  \ API and MCP server using your own keys, including by automated\n    agents acting on your behalf.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.distillmarkets.com/llms.txt\n  x-probed: https://distillmarkets.com\n"
source_yaml_url: https://artifacts.apis.io/distillmarkets-com/ai-preferences/distillmarkets-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from distillmarkets-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- Data
- SEC
- Artificial Intelligence
---
