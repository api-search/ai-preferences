---
api_specs:
- filename: biorxiv-details-api-openapi.yml
  format: yaml
  label: bioRxiv Details API
  slug: biorxiv-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biorxiv/openapi/biorxiv-details-api-openapi.yml
- filename: biorxiv-funder-api-openapi.yml
  format: yaml
  label: bioRxiv Funder API
  slug: biorxiv-funder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biorxiv/openapi/biorxiv-funder-api-openapi.yml
- filename: biorxiv-pub-api-openapi.yml
  format: yaml
  label: bioRxiv Pub API
  slug: biorxiv-pub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biorxiv/openapi/biorxiv-pub-api-openapi.yml
- filename: biorxiv-publisher-api-openapi.yml
  format: yaml
  label: bioRxiv Publisher API
  slug: biorxiv-publisher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biorxiv/openapi/biorxiv-publisher-api-openapi.yml
- filename: biorxiv-pubs-api-openapi.yml
  format: yaml
  label: bioRxiv Pubs API
  slug: biorxiv-pubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biorxiv/openapi/biorxiv-pubs-api-openapi.yml
- filename: biorxiv-sum-api-openapi.yml
  format: yaml
  label: bioRxiv Sum API
  slug: biorxiv-sum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biorxiv/openapi/biorxiv-sum-api-openapi.yml
- filename: biorxiv-usage-api-openapi.yml
  format: yaml
  label: bioRxiv Usage API
  slug: biorxiv-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biorxiv/openapi/biorxiv-usage-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: We believe this should apply not only to human readers but also to machine analysis of the content.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.biorxiv.org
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
name: bioRxiv
provenance_date: '2026-11-09'
provider_name: bioRxiv
provider_slug: biorxiv
slug: biorxiv-ai-preferences
source_date: '2026-11-09'
source_filename: biorxiv-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.biorxiv.org/content/about-biorxiv
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: bioRxiv\naid: biorxiv\nurl: https://www.biorxiv.org/content/about-biorxiv\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We believe this should apply not only to human readers but also to machine analysis of the content.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.biorxiv.org\n"
source_yaml_url: https://artifacts.apis.io/biorxiv/ai-preferences/biorxiv-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from bioRxiv's own page on 2026-11-09.
synthetic: false
tags:
- Biology
- Preprints
- Research
- Open Access
- Life Sciences
- Scientific Publications
- Research Repository
---
