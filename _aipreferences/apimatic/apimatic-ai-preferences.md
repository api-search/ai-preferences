---
api_specs:
- filename: apimatic-docs-portal-api-openapi.yml
  format: yaml
  label: APIMatic Portals API
  slug: apimatic-portals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apimatic/openapi/apimatic-docs-portal-api-openapi.yml
- filename: apimatic-sdk-api-openapi.yml
  format: yaml
  label: APIMatic SDK Generation API
  slug: apimatic-sdk-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apimatic/openapi/apimatic-sdk-api-openapi.yml
- filename: apimatic-transformation-api-openapi.yml
  format: yaml
  label: APIMatic Transformation API
  slug: apimatic-transformation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apimatic/openapi/apimatic-transformation-api-openapi.yml
- filename: apimatic-validation-api-openapi.yml
  format: yaml
  label: APIMatic Validation API
  slug: apimatic-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apimatic/openapi/apimatic-validation-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use a harvesting bot, robot, spider, scraper, or other unauthorized automated means to access apimatic.io or content featured on it for any purpose;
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
    llms_txt_url: https://www.apimatic.io/llms.txt
    x-probed: https://www.apimatic.io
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
name: APIMatic
provenance_date: '2026-11-09'
provider_name: APIMatic
provider_slug: apimatic
slug: apimatic-ai-preferences
source_date: '2026-11-09'
source_filename: apimatic-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.apimatic.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: APIMatic\naid: apimatic\nurl: https://www.apimatic.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use a harvesting bot, robot, spider, scraper, or other unauthorized automated means to access apimatic.io\n    or content featured on it for any purpose;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://www.apimatic.io/llms.txt\n  x-probed: https://www.apimatic.io\n"
source_yaml_url: https://artifacts.apis.io/apimatic/ai-preferences/apimatic-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from APIMatic's own page on 2026-11-09.
synthetic: false
tags:
- API Transformation
- Code Generation
- Developer Experience
- Developer Tools
- Documentation
- SDK Generation
- OpenAPI
---
