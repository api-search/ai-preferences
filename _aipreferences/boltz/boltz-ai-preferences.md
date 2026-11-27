---
api_specs:
- filename: boltz-admin-api-openapi.yml
  format: yaml
  label: Boltz Admin API
  slug: boltz-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltz/openapi/boltz-admin-api-openapi.yml
- filename: boltz-auth-api-openapi.yml
  format: yaml
  label: Boltz Auth API
  slug: boltz-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltz/openapi/boltz-auth-api-openapi.yml
- filename: boltz-cli-api-openapi.yml
  format: yaml
  label: Boltz CLI API
  slug: boltz-cli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltz/openapi/boltz-cli-api-openapi.yml
- filename: boltz-predictions-api-openapi.yml
  format: yaml
  label: Boltz Predictions API
  slug: boltz-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltz/openapi/boltz-predictions-api-openapi.yml
- filename: boltz-protein-api-openapi.yml
  format: yaml
  label: Boltz Protein API
  slug: boltz-protein-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltz/openapi/boltz-protein-api-openapi.yml
- filename: boltz-share-links-api-openapi.yml
  format: yaml
  label: Boltz Share Links API
  slug: boltz-share-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltz/openapi/boltz-share-links-api-openapi.yml
- filename: boltz-small-molecule-api-openapi.yml
  format: yaml
  label: Boltz Small Molecule API
  slug: boltz-small-molecule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltz/openapi/boltz-small-molecule-api-openapi.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://boltz.com/llms.txt
    x-probed: https://boltz.bio
  train_ai:
    stance: prohibited
    text: Boltz will not use any Customer Materials to train its models without Customer’s prior authorization.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Boltz
provenance_date: '2026-11-09'
provider_name: Boltz
provider_slug: boltz
slug: boltz-ai-preferences
source_date: '2026-11-09'
source_filename: boltz-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.boltz.com/terms-of-service/terms-of-service.md
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Boltz\naid: boltz\nurl: https://docs.boltz.com/terms-of-service/terms-of-service.md\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Boltz will not use any Customer Materials to train its models without Customer’s prior authorization.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://boltz.com/llms.txt\n\
  \  x-probed: https://boltz.bio\n"
source_yaml_url: https://artifacts.apis.io/boltz/ai-preferences/boltz-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Boltz's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Digital Biology
- Drug Discovery
- Artificial Intelligence
- Machine Learning
- Protein Design
- Structure Prediction
- Life Sciences
- Compute
---
