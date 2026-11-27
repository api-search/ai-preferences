---
api_specs:
- filename: graphite-com-authentication-api-openapi.yml
  format: yaml
  label: Graphite Authentication API
  slug: graphite-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphite-com/openapi/graphite-com-authentication-api-openapi.yml
- filename: graphite-com-github-app-api-openapi.yml
  format: yaml
  label: Graphite GitHub App API
  slug: graphite-com-github-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphite-com/openapi/graphite-com-github-app-api-openapi.yml
- filename: graphite-com-merge-queue-api-openapi.yml
  format: yaml
  label: Graphite Merge Queue API
  slug: graphite-com-merge-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphite-com/openapi/graphite-com-merge-queue-api-openapi.yml
- filename: graphite-com-stacks-api-openapi.yml
  format: yaml
  label: Graphite Stacks API
  slug: graphite-com-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphite-com/openapi/graphite-com-stacks-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (h) attempt to gain unauthorized access to, interfere with, damage or disrupt the Services, accounts registered to other users, or the computer systems or networks connected to the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services may provide Customer with access to large language models (LLMs) and other machine learning or artificial intelligence features (“ AI Features ”).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://graphite.dev
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: use the AI Features or any Output to develop, train or improve any AI or ML models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Graphite
provenance_date: '2026-11-09'
provider_name: Graphite
provider_slug: graphite-com
slug: graphite-com-ai-preferences
source_date: '2026-11-09'
source_filename: graphite-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://graphite.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Graphite\naid: graphite-com\nurl: https://graphite.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: use the AI Features or any Output to develop, train or improve any AI or ML models\nai_use:\n  stance: allowed\n  text: The Services may provide Customer with access to large language models (LLMs) and other machine learning\n    or artificial intelligence features (“ AI Features ”).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (h) attempt to gain\
  \ unauthorized access to, interfere with, damage or disrupt the Services, accounts registered\n    to other users, or the computer systems or networks connected to the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://graphite.dev\n"
source_yaml_url: https://artifacts.apis.io/graphite-com/ai-preferences/graphite-com-ai-preferences.yml
stated_fields:
- train_genai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Graphite's own page on 2026-11-09.
synthetic: false
tags:
- Code Review
- Stacked PRs
- merge-queue
- AI Code Review
- Developer Tools
- GitHub
---
