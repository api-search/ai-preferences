---
api_specs:
- filename: stotles-buyers-api-openapi.yml
  format: yaml
  label: Stotles Buyers API
  slug: stotles-buyers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stotles/openapi/stotles-buyers-api-openapi.yml
- filename: stotles-frameworks-api-openapi.yml
  format: yaml
  label: Stotles Frameworks API
  slug: stotles-frameworks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stotles/openapi/stotles-frameworks-api-openapi.yml
- filename: stotles-notices-api-openapi.yml
  format: yaml
  label: Stotles Notices API
  slug: stotles-notices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stotles/openapi/stotles-notices-api-openapi.yml
- filename: stotles-suppliers-api-openapi.yml
  format: yaml
  label: Stotles Suppliers API
  slug: stotles-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stotles/openapi/stotles-suppliers-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use manual or automated software, devices, scripts, robots or other means or processes to access, crawl, scrape, copy or duplicate any content on the Stotles Website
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
    llms_txt_url: https://www.stotles.com/llms.txt
    x-probed: https://www.stotles.com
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
name: Stotles
provenance_date: '2026-11-10'
provider_name: Stotles
provider_slug: stotles
slug: stotles-ai-preferences
source_date: '2026-11-10'
source_filename: stotles-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.stotles.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Stotles\naid: stotles\nurl: https://www.stotles.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use manual or automated software, devices, scripts, robots or other means or processes to access, crawl,\n    scrape, copy or duplicate any content on the Stotles Website\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.stotles.com/llms.txt\n  x-probed: https://www.stotles.com\n"
source_yaml_url: https://artifacts.apis.io/stotles/ai-preferences/stotles-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Stotles's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Procurement
- Public Sector
- Government
- Tenders
- Sales Intelligence
- B2G
- Market Intelligence
- OpenAPI
- MCP
- Agent-Native
- Contract Awards
- Framework Agreements
- CPV
- United Kingdom
- Ireland
- GovTech
---
