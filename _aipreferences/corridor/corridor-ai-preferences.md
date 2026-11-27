---
api_specs:
- filename: corridor-dashboard-api-openapi.yml
  format: yaml
  label: Corridor Dashboard API
  slug: corridor-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corridor/openapi/corridor-dashboard-api-openapi.yml
- filename: corridor-findings-api-openapi.yml
  format: yaml
  label: Corridor Findings API
  slug: corridor-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corridor/openapi/corridor-findings-api-openapi.yml
- filename: corridor-guardrails-api-openapi.yml
  format: yaml
  label: Corridor Guardrails API
  slug: corridor-guardrails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corridor/openapi/corridor-guardrails-api-openapi.yml
- filename: corridor-pr-reviews-api-openapi.yml
  format: yaml
  label: Corridor PR Reviews API
  slug: corridor-pr-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corridor/openapi/corridor-pr-reviews-api-openapi.yml
- filename: corridor-projects-api-openapi.yml
  format: yaml
  label: Corridor Projects API
  slug: corridor-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corridor/openapi/corridor-projects-api-openapi.yml
- filename: corridor-teams-api-openapi.yml
  format: yaml
  label: Corridor Teams API
  slug: corridor-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corridor/openapi/corridor-teams-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any meta tags, "hidden text", robots, spiders, crawlers, or other tools, whether manual or automated, to collect, scrape, index, mine, republish, redistribute, transmit, sell, license or download the Corridor Service (or any part thereof) or the personal information of others without Corridor's prior written permission or authorization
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
    llms_txt_url: null
    x-probed: https://corridor.dev
  train_ai:
    stance: conditional
    text: Corridor may use Customer Data, or any AI Input or AI Output based on Customer Data for training, improving, or developing its AI Features or other machine learning models.
  train_genai:
    stance: conditional
    text: Corridor may use Customer Data, or any AI Input or AI Output based on Customer Data for training, improving, or developing its AI Features or other machine learning models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Corridor
provenance_date: '2026-11-09'
provider_name: Corridor
provider_slug: corridor
slug: corridor-ai-preferences
source_date: '2026-11-09'
source_filename: corridor-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.corridor.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Corridor\naid: corridor\nurl: https://www.corridor.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Corridor may use Customer Data, or any AI Input or AI Output based on Customer Data for training, improving,\n    or developing its AI Features or other machine learning models.\ntrain_genai:\n  stance: conditional\n  text: Corridor may use Customer Data, or any AI Input or AI Output based on Customer Data for training, improving,\n    or developing its AI Features or other machine learning models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any meta tags, \"hidden text\", robots, spiders, crawlers, or other tools, whether manual or automated,\n    to collect, scrape, index, mine, republish, redistribute, transmit, sell, license or download the Corridor Service\n    (or any part thereof) or the personal information of others without Corridor's prior written permission or authorization\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://corridor.dev\n"
source_yaml_url: https://artifacts.apis.io/corridor/ai-preferences/corridor-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Corridor's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Security
- Application Security
- AI Coding
- Code Security
- Developer Tools
- Guardrails
- MCP
- Static Analysis
- DevSecOps
---
