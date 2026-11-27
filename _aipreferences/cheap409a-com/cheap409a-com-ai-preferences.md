---
api_specs:
- filename: cheap409a-com-enquiry-api-openapi.yml
  format: yaml
  label: Cheap 409A Enquiry API
  slug: cheap409a-com-enquiry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheap409a-com/openapi/cheap409a-com-enquiry-api-openapi.yml
- filename: cheap409a-com-guide-api-openapi.yml
  format: yaml
  label: Cheap 409A Guide API
  slug: cheap409a-com-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheap409a-com/openapi/cheap409a-com-guide-api-openapi.yml
- filename: cheap409a-com-mcp-api-openapi.yml
  format: yaml
  label: Cheap 409A MCP API
  slug: cheap409a-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheap409a-com/openapi/cheap409a-com-mcp-api-openapi.yml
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
    llms_txt_url: https://cheap409a.com/llms.txt
    x-probed: https://cheap409a.com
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
name: Cheap 409A
provenance_date: '2026-11-09'
provider_name: Cheap 409A
provider_slug: cheap409a-com
slug: cheap409a-com-ai-preferences
source_date: '2026-11-09'
source_filename: cheap409a-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cheap409a.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cheap 409A\naid: cheap409a-com\nurl: https://cheap409a.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scraping that removes attribution, or republishing tables wholesale without a link, is not permitted.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://cheap409a.com/llms.txt\n\
  \  x-probed: https://cheap409a.com\n"
source_yaml_url: https://artifacts.apis.io/cheap409a-com/ai-preferences/cheap409a-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Cheap 409A's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Valuation
- Startups
- Finance
- Pricing
---
