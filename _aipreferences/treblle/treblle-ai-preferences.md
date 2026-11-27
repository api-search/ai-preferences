---
api_specs:
- filename: treblle-analytics-api-openapi.yml
  format: yaml
  label: Treblle Analytics API
  slug: treblle-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treblle/openapi/treblle-analytics-api-openapi.yml
- filename: treblle-endpoints-api-openapi.yml
  format: yaml
  label: Treblle Endpoints API
  slug: treblle-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treblle/openapi/treblle-endpoints-api-openapi.yml
- filename: treblle-governance-api-openapi.yml
  format: yaml
  label: Treblle Governance API
  slug: treblle-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treblle/openapi/treblle-governance-api-openapi.yml
- filename: treblle-members-api-openapi.yml
  format: yaml
  label: Treblle Members API
  slug: treblle-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treblle/openapi/treblle-members-api-openapi.yml
- filename: treblle-projects-api-openapi.yml
  format: yaml
  label: Treblle Projects API
  slug: treblle-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treblle/openapi/treblle-projects-api-openapi.yml
- filename: treblle-requests-api-openapi.yml
  format: yaml
  label: Treblle Requests API
  slug: treblle-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treblle/openapi/treblle-requests-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use manual or automated means to trawl, mine, scrape, frame, or mirror the Platform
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.treblle.com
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
name: Treblle
provenance_date: '2026-11-10'
provider_name: Treblle
provider_slug: treblle
slug: treblle-ai-preferences
source_date: '2026-11-10'
source_filename: treblle-ai-preferences.yml
source_heading: AI Preferences
source_page: https://treblle.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Treblle\naid: treblle\nurl: https://treblle.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use manual or automated means to trawl, mine, scrape, frame, or mirror the Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.treblle.com\n"
source_yaml_url: https://artifacts.apis.io/treblle/ai-preferences/treblle-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Treblle's own page on 2026-11-10.
synthetic: false
tags:
- Analytics
- Artificial Intelligence
- Developer Experience
- Documentation
- Governance
- Insights
- Observability
- Platform
- Security
- Testing
- API Analytics
- API Documentation
- API Governance
- API Observability
- API Security
---
