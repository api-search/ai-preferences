---
api_specs:
- filename: 3gppscout-com-analysis-api-openapi.yml
  format: yaml
  label: 3GPP Scout Analysis API
  slug: 3gppscout-com-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-analysis-api-openapi.yml
- filename: 3gppscout-com-documents-api-openapi.yml
  format: yaml
  label: 3GPP Scout Documents API
  slug: 3gppscout-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-documents-api-openapi.yml
- filename: 3gppscout-com-follow-api-openapi.yml
  format: yaml
  label: 3GPP Scout Follow API
  slug: 3gppscout-com-follow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-follow-api-openapi.yml
- filename: 3gppscout-com-images-api-openapi.yml
  format: yaml
  label: 3GPP Scout Images API
  slug: 3gppscout-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-images-api-openapi.yml
- filename: 3gppscout-com-meetings-api-openapi.yml
  format: yaml
  label: 3GPP Scout Meetings API
  slug: 3gppscout-com-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-meetings-api-openapi.yml
- filename: 3gppscout-com-news-api-openapi.yml
  format: yaml
  label: 3GPP Scout News API
  slug: 3gppscout-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-news-api-openapi.yml
- filename: 3gppscout-com-organizations-api-openapi.yml
  format: yaml
  label: 3GPP Scout Organizations API
  slug: 3gppscout-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-organizations-api-openapi.yml
- filename: 3gppscout-com-positions-api-openapi.yml
  format: yaml
  label: 3GPP Scout Positions API
  slug: 3gppscout-com-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-positions-api-openapi.yml
- filename: 3gppscout-com-rfcs-api-openapi.yml
  format: yaml
  label: 3GPP Scout Rfcs API
  slug: 3gppscout-com-rfcs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-rfcs-api-openapi.yml
- filename: 3gppscout-com-search-api-openapi.yml
  format: yaml
  label: 3GPP Scout Search API
  slug: 3gppscout-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-search-api-openapi.yml
- filename: 3gppscout-com-sections-api-openapi.yml
  format: yaml
  label: 3GPP Scout Sections API
  slug: 3gppscout-com-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-sections-api-openapi.yml
- filename: 3gppscout-com-system-api-openapi.yml
  format: yaml
  label: 3GPP Scout System API
  slug: 3gppscout-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-system-api-openapi.yml
- filename: 3gppscout-com-tdocs-api-openapi.yml
  format: yaml
  label: 3GPP Scout Tdocs API
  slug: 3gppscout-com-tdocs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3gppscout-com/openapi/3gppscout-com-tdocs-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Connecting an MCP client authorizes it to use Scout tools within your account permissions and request limits.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: Purchases are not available inside the ChatGPT or Codex plugin.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://3gppscout.com/llms.txt
    x-probed: https://3gppscout.com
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
name: 3GPP Scout
provenance_date: '2026-11-09'
provider_name: 3GPP Scout
provider_slug: 3gppscout-com
slug: 3gppscout-com-ai-preferences
source_date: '2026-11-09'
source_filename: 3gppscout-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://3gppscout.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 3GPP Scout\naid: 3gppscout-com\nurl: https://3gppscout.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Connecting an MCP client authorizes it to use Scout tools within your account permissions and request limits.\nagent_purchases:\n  stance: prohibited\n  text: Purchases are not available inside the ChatGPT or Codex plugin.\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://3gppscout.com/llms.txt\n  x-probed: https://3gppscout.com\n"
source_yaml_url: https://artifacts.apis.io/3gppscout-com/ai-preferences/3gppscout-com-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from 3GPP Scout's own page on 2026-11-09.
synthetic: false
tags:
- 3GPP
- Standards
- Search
- Artificial Intelligence
---
