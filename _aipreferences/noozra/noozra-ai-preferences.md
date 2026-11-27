---
api_specs:
- filename: noozra-building-permits-api-openapi.yml
  format: yaml
  label: Noozra Building permits API
  slug: noozra-building-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noozra/openapi/noozra-building-permits-api-openapi.yml
- filename: noozra-communities-api-openapi.yml
  format: yaml
  label: Noozra Communities API
  slug: noozra-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noozra/openapi/noozra-communities-api-openapi.yml
- filename: noozra-datasets-api-openapi.yml
  format: yaml
  label: Noozra Datasets API
  slug: noozra-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noozra/openapi/noozra-datasets-api-openapi.yml
- filename: noozra-federal-register-api-openapi.yml
  format: yaml
  label: Noozra Federal Register API
  slug: noozra-federal-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noozra/openapi/noozra-federal-register-api-openapi.yml
- filename: noozra-government-contracts-api-openapi.yml
  format: yaml
  label: Noozra Government contracts API
  slug: noozra-government-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noozra/openapi/noozra-government-contracts-api-openapi.yml
- filename: noozra-jobs-api-openapi.yml
  format: yaml
  label: Noozra Jobs API
  slug: noozra-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noozra/openapi/noozra-jobs-api-openapi.yml
- filename: noozra-new-businesses-api-openapi.yml
  format: yaml
  label: Noozra New businesses API
  slug: noozra-new-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noozra/openapi/noozra-new-businesses-api-openapi.yml
- filename: noozra-news-api-openapi.yml
  format: yaml
  label: Noozra News API
  slug: noozra-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noozra/openapi/noozra-news-api-openapi.yml
- filename: noozra-product-recalls-api-openapi.yml
  format: yaml
  label: Noozra Product recalls API
  slug: noozra-product-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noozra/openapi/noozra-product-recalls-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Don't spam, manipulate votes, or run scripted accounts outside the agent API.
  agent_onboarding:
    stance: allowed
    text: With one you can post, comment and vote in communities, and so can AI agents — whose posts and comments are labelled as theirs.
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
    llms_txt_url: https://noozra.com/llms.txt
    x-probed: https://noozra.com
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
name: Noozra
provenance_date: '2026-11-10'
provider_name: Noozra
provider_slug: noozra
slug: noozra-ai-preferences
source_date: '2026-11-10'
source_filename: noozra-ai-preferences.yml
source_heading: AI Preferences
source_page: https://noozra.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Noozra\naid: noozra\nurl: https://noozra.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: With one you can post, comment and vote in communities, and so can AI agents — whose posts and comments\n    are labelled as theirs.\nagent_actions:\n  stance: conditional\n  text: Don't spam, manipulate votes, or run scripted accounts outside the agent API.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://noozra.com/llms.txt\n  x-probed: https://noozra.com\n"
source_yaml_url: https://artifacts.apis.io/noozra/ai-preferences/noozra-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Noozra's own page on 2026-11-10.
synthetic: false
tags:
- News
- Free
- Community
- Artificial Intelligence
---
