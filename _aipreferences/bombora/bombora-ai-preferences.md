---
api_specs:
- filename: bombora-intent-api-openapi.yml
  format: yaml
  label: Bombora Intent API
  slug: bombora-intent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-intent-api-openapi.yml
- filename: bombora-accounts-api-openapi.yml
  format: yaml
  label: Bombora Accounts API
  slug: bombora-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-accounts-api-openapi.yml
- filename: bombora-activate-api-openapi.yml
  format: yaml
  label: Bombora Activate API
  slug: bombora-activate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-activate-api-openapi.yml
- filename: bombora-data-api-openapi.yml
  format: yaml
  label: Bombora Data API
  slug: bombora-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-data-api-openapi.yml
- filename: bombora-demographic-api-openapi.yml
  format: yaml
  label: Bombora Demographic API
  slug: bombora-demographic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-demographic-api-openapi.yml
- filename: bombora-destinations-api-openapi.yml
  format: yaml
  label: Bombora Destinations API
  slug: bombora-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-destinations-api-openapi.yml
- filename: bombora-digital-audience-builder-dab-api-api-openapi.yml
  format: yaml
  label: Bombora Digital Audience Builder (DAB) API
  slug: bombora-digital-audience-builder-dab-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-digital-audience-builder-dab-api-api-openapi.yml
- filename: bombora-estimate-api-openapi.yml
  format: yaml
  label: Bombora Estimate API
  slug: bombora-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-estimate-api-openapi.yml
- filename: bombora-events-api-openapi.yml
  format: yaml
  label: Bombora Events API
  slug: bombora-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-events-api-openapi.yml
- filename: bombora-firmographic-api-openapi.yml
  format: yaml
  label: Bombora Firmographic API
  slug: bombora-firmographic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-firmographic-api-openapi.yml
- filename: bombora-geographic-api-openapi.yml
  format: yaml
  label: Bombora Geographic API
  slug: bombora-geographic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-geographic-api-openapi.yml
- filename: bombora-install-data-api-openapi.yml
  format: yaml
  label: Bombora Install Data API
  slug: bombora-install-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-install-data-api-openapi.yml
- filename: bombora-signaldefinition-api-openapi.yml
  format: yaml
  label: Bombora Signal Definition API
  slug: bombora-signaldefinition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-signaldefinition-api-openapi.yml
- filename: bombora-suspend-api-openapi.yml
  format: yaml
  label: Bombora Suspend API
  slug: bombora-suspend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-suspend-api-openapi.yml
- filename: bombora-oauth-api-openapi.yml
  format: yaml
  label: Bombora OAUTH API
  slug: bombora-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-oauth-api-openapi.yml
- filename: bombora-account-lists-api-openapi.yml
  format: yaml
  label: Bombora account lists API
  slug: bombora-account-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-account-lists-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: any query, creation command, or data modification initiated by an external AI system or agent authenticated under your credentials will be deemed an action authorized by you.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: 'If you connect external AI systems, automated workflows, or third-party platforms to Bombora’s AI Services:'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://bombora.com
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
name: Bombora
provenance_date: '2026-11-09'
provider_name: Bombora
provider_slug: bombora
slug: bombora-ai-preferences
source_date: '2026-11-09'
source_filename: bombora-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bombora.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bombora\naid: bombora\nurl: https://bombora.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 'If you connect external AI systems, automated workflows, or third-party platforms to Bombora’s AI Services:'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: any query, creation command, or data modification initiated by an external AI system or agent authenticated\n    under your credentials will be deemed an action authorized by you.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://bombora.com\n"
source_yaml_url: https://artifacts.apis.io/bombora/ai-preferences/bombora-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Bombora's own page on 2026-11-09.
synthetic: false
tags:
- Intent Data
- B2B Intent
- Company Surge
- Account Based Marketing
- Sales Intelligence
- Marketing Intelligence
- Identity Resolution
- Audience Activation
- Data Cooperative
- Webhook
- Reference Data
- AdTech
- MarTech
- B2B
- Account Lists
- Digital Audience Builder
- OpenAPI
---
