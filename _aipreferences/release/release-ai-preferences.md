---
api_specs:
- filename: release-accounts-api-openapi.yml
  format: yaml
  label: Release Accounts API
  slug: release-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-accounts-api-openapi.yml
- filename: release-apps-api-openapi.yml
  format: yaml
  label: Release Apps API
  slug: release-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-apps-api-openapi.yml
- filename: release-builds-api-openapi.yml
  format: yaml
  label: Release Builds API
  slug: release-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-builds-api-openapi.yml
- filename: release-clusters-api-openapi.yml
  format: yaml
  label: Release Clusters API
  slug: release-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-clusters-api-openapi.yml
- filename: release-configs-api-openapi.yml
  format: yaml
  label: Release Configs API
  slug: release-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-configs-api-openapi.yml
- filename: release-deploys-api-openapi.yml
  format: yaml
  label: Release Deploys API
  slug: release-deploys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-deploys-api-openapi.yml
- filename: release-environments-api-openapi.yml
  format: yaml
  label: Release Environments API
  slug: release-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-environments-api-openapi.yml
- filename: release-instances-api-openapi.yml
  format: yaml
  label: Release Instances API
  slug: release-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-instances-api-openapi.yml
- filename: release-remote-development-api-openapi.yml
  format: yaml
  label: Release Remote Development API
  slug: release-remote-development-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-remote-development-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any means of automated data collection ("scraping") or indexing ("crawling"), including by use of data mining tools, scripts, repeated data requests, automated systems ("robots")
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
    x-probed: https://release.com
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
name: Release
provenance_date: '2026-11-10'
provider_name: Release
provider_slug: release
slug: release-ai-preferences
source_date: '2026-11-10'
source_filename: release-ai-preferences.yml
source_heading: AI Preferences
source_page: https://release.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Release\naid: release\nurl: https://release.com/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any means of automated data collection (\"scraping\") or indexing (\"crawling\"), including by use of data\n    mining tools, scripts, repeated data requests, automated systems (\"robots\")\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://release.com\n"
source_yaml_url: https://artifacts.apis.io/release/ai-preferences/release-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Release's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Developer Tools
- Ephemeral Environments
- Platform Engineering
- Deployment
- Kubernetes
- Environments as a Service
- DevOps
- CI/CD
- AI Sandbox
---
