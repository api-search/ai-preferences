---
api_specs:
- filename: trellistech-properties-api-openapi.yml
  format: yaml
  label: Trellis Properties API
  slug: trellistech-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellistech/openapi/trellistech-properties-api-openapi.yml
- filename: trellistech-tasks-api-openapi.yml
  format: yaml
  label: Trellis Tasks API
  slug: trellistech-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellistech/openapi/trellistech-tasks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Using or launching any automated system, including robots, crawlers, and similar applications, to collect and compile content from the Trellis Platform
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
    llms_txt_url: https://www.trellistech.com/llms.txt
    x-probed: https://www.trellistech.com
  train_ai:
    stance: conditional
    text: Trellis may use anonymized and aggregated data derived from the Customer's use of AI Services to improve the AI models and overall service quality.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Trellis
provenance_date: '2026-11-10'
provider_name: Trellis
provider_slug: trellistech
slug: trellistech-ai-preferences
source_date: '2026-11-10'
source_filename: trellistech-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.trellistech.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Trellis\naid: trellistech\nurl: https://www.trellistech.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Trellis may use anonymized and aggregated data derived from the Customer's use of AI Services to improve\n    the AI models and overall service quality.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Using or launching any automated system, including robots, crawlers, and similar applications, to collect\n    and compile content from\
  \ the Trellis Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.trellistech.com/llms.txt\n  x-probed: https://www.trellistech.com\n"
source_yaml_url: https://artifacts.apis.io/trellistech/ai-preferences/trellistech-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Trellis's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Property Management
- Vacation Rentals
- Short-Term Rental
- AI Agents
- Hospitality
- Task Management
- MCP
---
