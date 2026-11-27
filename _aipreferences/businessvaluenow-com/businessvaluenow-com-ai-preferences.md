---
api_specs:
- filename: businessvaluenow-com-enquiry-api-openapi.yml
  format: yaml
  label: Business Value Now Enquiry API
  slug: businessvaluenow-com-enquiry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/businessvaluenow-com/openapi/businessvaluenow-com-enquiry-api-openapi.yml
- filename: businessvaluenow-com-guide-api-openapi.yml
  format: yaml
  label: Business Value Now Guide API
  slug: businessvaluenow-com-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/businessvaluenow-com/openapi/businessvaluenow-com-guide-api-openapi.yml
- filename: businessvaluenow-com-mcp-api-openapi.yml
  format: yaml
  label: Business Value Now MCP API
  slug: businessvaluenow-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/businessvaluenow-com/openapi/businessvaluenow-com-mcp-api-openapi.yml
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
    llms_txt_url: https://businessvaluenow.com/llms.txt
    x-probed: https://businessvaluenow.com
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
name: Business Value Now
provenance_date: '2026-11-09'
provider_name: Business Value Now
provider_slug: businessvaluenow-com
slug: businessvaluenow-com-ai-preferences
source_date: '2026-11-09'
source_filename: businessvaluenow-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://businessvaluenow.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Business Value Now\naid: businessvaluenow-com\nurl: https://businessvaluenow.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scraping that removes attribution, or republishing tables wholesale without a link, is not permitted.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://businessvaluenow.com/llms.txt\n\
  \  x-probed: https://businessvaluenow.com\n"
source_yaml_url: https://artifacts.apis.io/businessvaluenow-com/ai-preferences/businessvaluenow-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Business Value Now's own page on 2026-11-09.
synthetic: false
tags:
- Business Valuation
- Finance
- Education
- Entrepreneurship
- Small Business
---
