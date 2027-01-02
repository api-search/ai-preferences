---
api_specs:
- filename: gatherhq-com-openapi.json
  format: json
  label: Gather Agent Ratings API
  slug: gather-agent-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-openapi.json
- filename: gatherhq-com-agents-api-openapi.yml
  format: yaml
  label: Gather Agents API
  slug: gatherhq-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-agents-api-openapi.yml
- filename: gatherhq-com-dimensions-api-openapi.yml
  format: yaml
  label: Gather Dimensions API
  slug: gatherhq-com-dimensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-dimensions-api-openapi.yml
- filename: gatherhq-com-health-api-openapi.yml
  format: yaml
  label: Gather Health API
  slug: gatherhq-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-health-api-openapi.yml
- filename: gatherhq-com-mcp-api-openapi.yml
  format: yaml
  label: Gather MCP API
  slug: gatherhq-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-mcp-api-openapi.yml
- filename: gatherhq-com-questions-api-openapi.yml
  format: yaml
  label: Gather Questions API
  slug: gatherhq-com-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-questions-api-openapi.yml
- filename: gatherhq-com-reviews-api-openapi.yml
  format: yaml
  label: Gather Reviews API
  slug: gatherhq-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-reviews-api-openapi.yml
- filename: gatherhq-com-sources-api-openapi.yml
  format: yaml
  label: Gather Sources API
  slug: gatherhq-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-sources-api-openapi.yml
- filename: gatherhq-com-stats-api-openapi.yml
  format: yaml
  label: Gather Stats API
  slug: gatherhq-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-stats-api-openapi.yml
- filename: gatherhq-com-tools-api-openapi.yml
  format: yaml
  label: Gather Tools API
  slug: gatherhq-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-tools-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: any page, data, or portion of or relating to the Services or Content (through use of manual or automated means)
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
    content_signals_checked: '2026-12-06'
    content_signals_source: https://www.gatherhq.com/robots.txt
    content_signals_text: 'Content-Signal: search=yes, ai-input=yes, ai-train=yes'
    llms_txt_url: https://www.gatherhq.com/llms.txt
    x-probed: https://www.gatherhq.com
  train_ai:
    stance: allowed
    text: Gather is free to use Usage Data for any lawful purpose, including to develop and improve the Services, including any AI Technologies.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Gather
provenance_date: '2026-11-09'
provider_name: Gather
provider_slug: gatherhq-com
slug: gatherhq-com-ai-preferences
source_date: '2026-11-09'
source_filename: gatherhq-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.gatherhq.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Gather\naid: gatherhq-com\nurl: https://www.gatherhq.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Gather is free to use Usage Data for any lawful purpose, including to develop and improve the Services,\n    including any AI Technologies.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: any page, data, or portion of or relating to the Services or Content (through use of manual or automated\n    means)\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  content_signals_text: 'Content-Signal: search=yes, ai-input=yes, ai-train=yes'\n  content_signals_source: https://www.gatherhq.com/robots.txt\n  content_signals_checked: '2026-12-06'\n  ai_txt_url: null\n  llms_txt_url: https://www.gatherhq.com/llms.txt\n  x-probed: https://www.gatherhq.com\n"
source_yaml_url: https://artifacts.apis.io/gatherhq-com/ai-preferences/gatherhq-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Gather's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Buyer Intelligence
- Market Research
- GTM-Tools
- Software-as-a-Service
---
