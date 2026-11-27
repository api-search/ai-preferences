---
api_specs:
- filename: github-actions-oidc-api-openapi.yml
  format: yaml
  label: GitHub Actions OIDC API
  slug: github-actions-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/github-actions/openapi/github-actions-oidc-api-openapi.yml
- filename: github-actions-actions-api-openapi.yml
  format: yaml
  label: GitHub Actions Actions API
  slug: github-actions-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/github-actions/openapi/github-actions-actions-api-openapi.yml
- filename: github-actions-merge-queue-api-openapi.yml
  format: yaml
  label: GitHub Actions Merge Queue API
  slug: github-actions-merge-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/github-actions/openapi/github-actions-merge-queue-api-openapi.yml
claim_count: 5
description: ''
doc:
  agent_actions:
    stance: conditional
    text: A machine account is used exclusively for performing automated tasks.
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
    llms_txt_url: https://github.com/llms.txt
    x-probed: https://github.com
  train_ai:
    stance: conditional
    text: unless (a) you opt out through your account settings, or (b) your use of the Service is governed by a GitHub Customer Agreement or volume licensing agreement.
  train_genai:
    stance: conditional
    text: develop, train and improve artificial intelligence and machine learning models and technologies including those that power AI Features
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: GitHub Actions
provenance_date: '2026-11-09'
provider_name: GitHub Actions
provider_slug: github-actions
slug: github-actions-ai-preferences
source_date: '2026-11-09'
source_filename: github-actions-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.github.com/en/site-policy/github-terms/github-terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: GitHub Actions\naid: github-actions\nurl: https://docs.github.com/en/site-policy/github-terms/github-terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: unless (a) you opt out through your account settings, or (b) your use of the Service is governed by a GitHub\n    Customer Agreement or volume licensing agreement.\ntrain_genai:\n  stance: conditional\n  text: develop, train and improve artificial intelligence and machine learning models and technologies including\n    those that power AI Features\nai_use:\n  stance: allowed\n  text: We use your Inputs to generate Outputs\
  \ and provide the AI Features.\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by \"bots\" or other automated methods are not permitted.\nagent_actions:\n  stance: conditional\n  text: A machine account is used exclusively for performing automated tasks.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://github.com/llms.txt\n  x-probed: https://github.com\n"
source_yaml_url: https://artifacts.apis.io/github-actions/ai-preferences/github-actions-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 5 quoted statements, read from GitHub Actions's own page on 2026-11-09.
synthetic: false
tags:
- CI/CD
- Continuous Integration
- Continuous Deployment
- DevOps
- Pipelines
- Workflows
- Automation
- Developer Tools
- Software Development
- Build Automation
- T1
- GitHub
---
