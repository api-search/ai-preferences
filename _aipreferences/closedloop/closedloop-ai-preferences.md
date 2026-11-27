---
api_specs:
- filename: closedloop-analytics-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Analytics API
  slug: closedloop-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-analytics-api-openapi.yml
- filename: closedloop-competitors-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Competitors API
  slug: closedloop-competitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-competitors-api-openapi.yml
- filename: closedloop-context-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Context API
  slug: closedloop-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-context-api-openapi.yml
- filename: closedloop-customers-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Customers API
  slug: closedloop-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-customers-api-openapi.yml
- filename: closedloop-features-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Features API
  slug: closedloop-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-features-api-openapi.yml
- filename: closedloop-insights-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Insights API
  slug: closedloop-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-insights-api-openapi.yml
- filename: closedloop-integrations-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Integrations API
  slug: closedloop-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-integrations-api-openapi.yml
- filename: closedloop-meta-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Meta API
  slug: closedloop-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-meta-api-openapi.yml
- filename: closedloop-products-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Products API
  slug: closedloop-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-products-api-openapi.yml
- filename: closedloop-themes-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Themes API
  slug: closedloop-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-themes-api-openapi.yml
- filename: closedloop-usage-api-openapi.yml
  format: yaml
  label: ClosedLoop AI Usage API
  slug: closedloop-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/closedloop/openapi/closedloop-usage-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated means (bots, scrapers) to access the Service except through our official API, CLI, or MCP
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Processing of conversations using artificial intelligence to extract feedback insights, sentiment, and themes
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://closedloop.sh/llms.txt
    x-probed: https://www.closedloop.sh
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
name: ClosedLoop AI
provenance_date: '2026-11-09'
provider_name: ClosedLoop AI
provider_slug: closedloop
slug: closedloop-ai-preferences
source_date: '2026-11-09'
source_filename: closedloop-ai-preferences.yml
source_heading: AI Preferences
source_page: https://closedloop.sh/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ClosedLoop AI\naid: closedloop\nurl: https://closedloop.sh/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Processing of conversations using artificial intelligence to extract feedback insights, sentiment, and themes\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated means (bots, scrapers) to access the Service except through our official API, CLI, or MCP\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://closedloop.sh/llms.txt\n  x-probed: https://www.closedloop.sh\n"
source_yaml_url: https://artifacts.apis.io/closedloop/ai-preferences/closedloop-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from ClosedLoop AI's own page on 2026-11-09.
synthetic: false
tags:
- Product Intelligence
- Customer Feedback
- Voice of Customer
- Product Management
- AI Agents
- MCP
- SaaS Analytics
- A2A
- SCIM
- Product Discovery
---
