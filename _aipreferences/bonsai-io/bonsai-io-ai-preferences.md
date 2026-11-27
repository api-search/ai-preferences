---
api_specs:
- filename: bonsai-io-clusters-api-openapi.yml
  format: yaml
  label: Bonsai Clusters API
  slug: bonsai-io-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonsai-io/openapi/bonsai-io-clusters-api-openapi.yml
- filename: bonsai-io-plans-api-openapi.yml
  format: yaml
  label: Bonsai Plans API
  slug: bonsai-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonsai-io/openapi/bonsai-io-plans-api-openapi.yml
- filename: bonsai-io-releases-api-openapi.yml
  format: yaml
  label: Bonsai Releases API
  slug: bonsai-io-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonsai-io/openapi/bonsai-io-releases-api-openapi.yml
- filename: bonsai-io-spaces-api-openapi.yml
  format: yaml
  label: Bonsai Spaces API
  slug: bonsai-io-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonsai-io/openapi/bonsai-io-spaces-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by “bots” or other automated methods are not permitted.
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
    x-probed: https://bonsai.io
  train_ai:
    stance: conditional
    text: 'Unless we receive your prior written consent, we: (a) shall not access, process, or otherwise use Customer Data other than as necessary to facilitate the Services'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bonsai
provenance_date: '2026-11-09'
provider_name: Bonsai
provider_slug: bonsai-io
slug: bonsai-io-ai-preferences
source_date: '2026-11-09'
source_filename: bonsai-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bonsai.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bonsai\naid: bonsai-io\nurl: https://bonsai.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: 'Unless we receive your prior written consent, we: (a) shall not access, process, or otherwise use Customer\n    Data other than as necessary to facilitate the Services'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by “bots” or other automated methods are not permitted.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://bonsai.io\n"
source_yaml_url: https://artifacts.apis.io/bonsai-io/ai-preferences/bonsai-io-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
summary_line: 2 quoted statements, read from Bonsai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Search
- Elasticsearch
- OpenSearch
- Managed Service
- Vector Search
- Cloud Infrastructure
---
