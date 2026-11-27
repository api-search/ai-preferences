---
api_specs:
- filename: github-copilot-copilot-api-openapi.yml
  format: yaml
  label: GitHub Copilot Copilot API
  slug: github-copilot-copilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/github-copilot/openapi/github-copilot-copilot-api-openapi.yml
- filename: github-copilot-copilot-spaces-api-openapi.yml
  format: yaml
  label: GitHub Copilot Copilot Spaces API
  slug: github-copilot-copilot-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/github-copilot/openapi/github-copilot-copilot-spaces-api-openapi.yml
- filename: github-copilot-merge-queue-api-openapi.yml
  format: yaml
  label: GitHub Copilot Merge Queue API
  slug: github-copilot-merge-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/github-copilot/openapi/github-copilot-merge-queue-api-openapi.yml
- filename: github-copilot-pulls-api-openapi.yml
  format: yaml
  label: GitHub Copilot Pulls API
  slug: github-copilot-pulls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/github-copilot/openapi/github-copilot-pulls-api-openapi.yml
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
    llms_txt_url: https://github.com/llms.txt
    x-probed: https://github.com
  train_ai:
    stance: conditional
    text: You also grant GitHub and its Affiliates a license to collect and use your Inputs and Outputs to develop, train and improve artificial intelligence and machine learning models and technologies including those that power AI Features, unless (a) you opt out through your account settings
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: GitHub Copilot
provenance_date: '2026-11-09'
provider_name: GitHub Copilot
provider_slug: github-copilot
slug: github-copilot-ai-preferences
source_date: '2026-11-09'
source_filename: github-copilot-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.github.com/en/site-policy/github-terms/github-terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: GitHub Copilot\naid: github-copilot\nurl: https://docs.github.com/en/site-policy/github-terms/github-terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: You also grant GitHub and its Affiliates a license to collect and use your Inputs and Outputs to develop,\n    train and improve artificial intelligence and machine learning models and technologies including those that\n    power AI Features, unless (a) you opt out through your account settings\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We use your Inputs to generate Outputs and provide\
  \ the AI Features.\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by \"bots\" or other automated methods are not permitted.\nagent_actions:\n  stance: conditional\n  text: Abuse or excessively frequent requests to GitHub via the API may result in the temporary or permanent suspension\n    of your Account's access to the API.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://github.com/llms.txt\n  x-probed: https://github.com\n"
source_yaml_url: https://artifacts.apis.io/github-copilot/ai-preferences/github-copilot-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from GitHub Copilot's own page on 2026-11-09.
synthetic: false
tags:
- Agents
- Artificial Intelligence
- Code Generation
- Code Review
- Coding Agents
- Custom Instructions
- Developer Tools
- Extensions
- IDE
- Machine Learning
- MCP
- Metrics
- Productivity
---
