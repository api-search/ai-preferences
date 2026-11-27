---
api_specs:
- filename: aivshire-com-calculator-api-openapi.yml
  format: yaml
  label: AI vs Hire Calculator API
  slug: aivshire-com-calculator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivshire-com/openapi/aivshire-com-calculator-api-openapi.yml
- filename: aivshire-com-enquiry-api-openapi.yml
  format: yaml
  label: AI vs Hire Enquiry API
  slug: aivshire-com-enquiry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivshire-com/openapi/aivshire-com-enquiry-api-openapi.yml
- filename: aivshire-com-mcp-api-openapi.yml
  format: yaml
  label: AI vs Hire MCP API
  slug: aivshire-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivshire-com/openapi/aivshire-com-mcp-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scraping that removes attribution, or republishing tables wholesale without a link, is not permitted.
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
    llms_txt_url: https://aivshire.com/llms.txt
    x-probed: https://aivshire.com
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
name: AI vs Hire
provenance_date: '2026-11-09'
provider_name: AI vs Hire
provider_slug: aivshire-com
slug: aivshire-com-ai-preferences
source_date: '2026-11-09'
source_filename: aivshire-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aivshire.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AI vs Hire\naid: aivshire-com\nurl: https://aivshire.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scraping that removes attribution, or republishing tables wholesale without a link, is not permitted.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://aivshire.com/llms.txt\n  x-probed:\
  \ https://aivshire.com\n"
source_yaml_url: https://artifacts.apis.io/aivshire-com/ai-preferences/aivshire-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AI vs Hire's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Hiring
- Cost Comparison
- Finance
- Automation
---
