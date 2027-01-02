---
api_specs:
- filename: jam-discovery-api-openapi.yml
  format: yaml
  label: Jam Discovery API
  slug: jam-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jam/openapi/jam-discovery-api-openapi.yml
- filename: jam-health-api-openapi.yml
  format: yaml
  label: Jam Health API
  slug: jam-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jam/openapi/jam-health-api-openapi.yml
- filename: jam-identity-api-openapi.yml
  format: yaml
  label: Jam Identity API
  slug: jam-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jam/openapi/jam-identity-api-openapi.yml
- filename: jam-oauth-api-openapi.yml
  format: yaml
  label: Jam OAuth API
  slug: jam-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jam/openapi/jam-oauth-api-openapi.yml
- filename: jam-openapi-json-api-openapi.yml
  format: yaml
  label: Jam Openapi.json API
  slug: jam-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jam/openapi/jam-openapi-json-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: crawls, scrapes, spiders, or otherwise collects any page, data, content, or portion of the Service through manual or automated means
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
    llms_txt_url: https://jam.dev/docs/llms.txt
    x-probed: https://jam.dev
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
name: Jam
provenance_date: '2026-11-09'
provider_name: Jam
provider_slug: jam
slug: jam-ai-preferences
source_date: '2026-11-09'
source_filename: jam-ai-preferences.yml
source_heading: AI Preferences
source_page: https://jam.dev/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Jam\naid: jam\nurl: https://jam.dev/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: crawls, scrapes, spiders, or otherwise collects any page, data, content, or portion of the Service through\n    manual or automated means\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://jam.dev/docs/llms.txt\n\
  \  x-probed: https://jam.dev\n"
source_yaml_url: https://artifacts.apis.io/jam/ai-preferences/jam-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Jam's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Developer Tools
- Bug Reporting
- Debugging
- Quality Assurance
- Observability
- Screen Recording
- MCP
---
