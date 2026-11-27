---
api_specs:
- filename: sharethis-ai-summary-api-openapi.yml
  format: yaml
  label: ShareThis AI Summary API
  slug: sharethis-ai-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharethis/openapi/sharethis-ai-summary-api-openapi.yml
- filename: sharethis-apps-api-openapi.yml
  format: yaml
  label: ShareThis Apps API
  slug: sharethis-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharethis/openapi/sharethis-apps-api-openapi.yml
- filename: sharethis-audience-api-openapi.yml
  format: yaml
  label: ShareThis Audience API
  slug: sharethis-audience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharethis/openapi/sharethis-audience-api-openapi.yml
- filename: sharethis-authentication-api-openapi.yml
  format: yaml
  label: ShareThis Authentication API
  slug: sharethis-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharethis/openapi/sharethis-authentication-api-openapi.yml
- filename: sharethis-oauth-clients-api-openapi.yml
  format: yaml
  label: ShareThis OAuth Clients API
  slug: sharethis-oauth-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharethis/openapi/sharethis-oauth-clients-api-openapi.yml
- filename: sharethis-properties-api-openapi.yml
  format: yaml
  label: ShareThis Properties API
  slug: sharethis-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharethis/openapi/sharethis-properties-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access, index, or retrieve content from the Compliance Tools through the use of any automated device, robot, spider, or site search/retrieval application.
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
    x-probed: https://sharethis.com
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
name: ShareThis
provenance_date: '2026-11-10'
provider_name: ShareThis
provider_slug: sharethis
slug: sharethis-ai-preferences
source_date: '2026-11-10'
source_filename: sharethis-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sharethis.com/publisher-terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ShareThis\naid: sharethis\nurl: https://sharethis.com/publisher-terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access, index, or retrieve content from the Compliance Tools through the use of any automated\n    device, robot, spider, or site search/retrieval application.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://sharethis.com\n"
source_yaml_url: https://artifacts.apis.io/sharethis/ai-preferences/sharethis-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ShareThis's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Social Sharing
- Website Tools
- Audience Data
- AdTech
- Analytics
- Consent Management
- Publishing
- MCP
---
