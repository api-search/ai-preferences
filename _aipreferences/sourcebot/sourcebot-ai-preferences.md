---
api_specs:
- filename: sourcebot-enterprise-ee-api-openapi.yml
  format: yaml
  label: Sourcebot Enterprise (EE) API
  slug: sourcebot-enterprise-ee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcebot/openapi/sourcebot-enterprise-ee-api-openapi.yml
- filename: sourcebot-git-api-openapi.yml
  format: yaml
  label: Sourcebot Git API
  slug: sourcebot-git-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcebot/openapi/sourcebot-git-api-openapi.yml
- filename: sourcebot-repositories-api-openapi.yml
  format: yaml
  label: Sourcebot Repositories API
  slug: sourcebot-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcebot/openapi/sourcebot-repositories-api-openapi.yml
- filename: sourcebot-search-navigation-api-openapi.yml
  format: yaml
  label: Sourcebot Search & Navigation API
  slug: sourcebot-search-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcebot/openapi/sourcebot-search-navigation-api-openapi.yml
- filename: sourcebot-system-api-openapi.yml
  format: yaml
  label: Sourcebot System API
  slug: sourcebot-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcebot/openapi/sourcebot-system-api-openapi.yml
claim_count: 2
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
    llms_txt_url: https://www.sourcebot.dev/llms.txt
    x-probed: https://www.sourcebot.dev
  train_ai:
    stance: prohibited
    text: Provider will not use Customer Data or Customer Records to train, fine-tune, or otherwise improve any generative or machine learning models
  train_genai:
    stance: prohibited
    text: Provider will not use Customer Data or Customer Records to train, fine-tune, or otherwise improve any generative or machine learning models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sourcebot
provenance_date: '2026-11-10'
provider_name: Sourcebot
provider_slug: sourcebot
slug: sourcebot-ai-preferences
source_date: '2026-11-10'
source_filename: sourcebot-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sourcebot.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sourcebot\naid: sourcebot\nurl: https://www.sourcebot.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Provider will not use Customer Data or Customer Records to train, fine-tune, or otherwise improve any generative\n    or machine learning models\ntrain_genai:\n  stance: prohibited\n  text: Provider will not use Customer Data or Customer Records to train, fine-tune, or otherwise improve any generative\n    or machine learning models\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.sourcebot.dev/llms.txt\n  x-probed: https://www.sourcebot.dev\n"
source_yaml_url: https://artifacts.apis.io/sourcebot/ai-preferences/sourcebot-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Sourcebot's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Code Search
- Code Intelligence
- Developer Tools
- Source Code
- Version Control
- MCP
- AI Coding Agents
- Enterprise Search
- Self-Hosted
---
