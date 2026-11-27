---
api_specs:
- filename: github-container-registry-merge-queue-api-openapi.yml
  format: yaml
  label: GitHub Container Registry Merge Queue API
  slug: github-container-registry-merge-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/github-container-registry/openapi/github-container-registry-merge-queue-api-openapi.yml
- filename: github-container-registry-packages-api-openapi.yml
  format: yaml
  label: GitHub Container Registry Packages API
  slug: github-container-registry-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/github-container-registry/openapi/github-container-registry-packages-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Abuse or excessively frequent requests to GitHub via the API may result in the temporary or permanent suspension of your Account's access to the API.
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by "bots" or other automated methods are not permitted.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: We use your Inputs to generate Outputs and provide the AI Features.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://docs.github.com/llms.txt
    x-probed: https://docs.github.com
  train_ai:
    stance: conditional
    text: unless (a) you opt out through your account settings, or (b) your use of the Service is governed by a GitHub Customer Agreement or volume licensing agreement.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: GitHub Container Registry
provenance_date: '2026-11-09'
provider_name: GitHub Container Registry
provider_slug: github-container-registry
slug: github-container-registry-ai-preferences
source_date: '2026-11-09'
source_filename: github-container-registry-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.github.com/en/site-policy/github-terms/github-terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: GitHub Container Registry\naid: github-container-registry\nurl: https://docs.github.com/en/site-policy/github-terms/github-terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: unless (a) you opt out through your account settings, or (b) your use of the Service is governed by a GitHub\n    Customer Agreement or volume licensing agreement.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We use your Inputs to generate Outputs and provide the AI Features.\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by \"bots\" or other\
  \ automated methods are not permitted.\nagent_actions:\n  stance: conditional\n  text: Abuse or excessively frequent requests to GitHub via the API may result in the temporary or permanent suspension\n    of your Account's access to the API.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://docs.github.com/llms.txt\n  x-probed: https://docs.github.com\n"
source_yaml_url: https://artifacts.apis.io/github-container-registry/ai-preferences/github-container-registry-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from GitHub Container Registry's own page on 2026-11-09.
synthetic: false
tags:
- Container Images
- Containers
- GitHub
- Packages
- Registry
- OCI
- Docker
---
