---
api_specs:
- filename: cubic-dev-analytics-api-openapi.yml
  format: yaml
  label: cubic Analytics API
  slug: cubic-dev-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cubic-dev/openapi/cubic-dev-analytics-api-openapi.yml
- filename: cubic-dev-organizations-api-openapi.yml
  format: yaml
  label: cubic Organizations API
  slug: cubic-dev-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cubic-dev/openapi/cubic-dev-organizations-api-openapi.yml
claim_count: 3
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
    text: we may share User Content and/or User Data strictly as needed with third-party AI providers (e.g., OpenAI, Anthropic). This information is used solely to provide requested AI services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.cubic.dev/llms.txt
    x-probed: https://www.cubic.dev
  train_ai:
    stance: allowed
    text: you grant cubic a non-exclusive, worldwide, royalty-free license to use, process, copy, analyze, evaluate, and create derivative works from information from your use of the Service, including User Content, pull-request information, review results, prompts, feedback, and related metadata, to operate, protect, evaluate, train, fine-tune, and improve cubic
  train_genai:
    stance: allowed
    text: including AI systems used for code review, software development, security analysis, and related developer workflows.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: cubic
provenance_date: '2026-11-09'
provider_name: cubic
provider_slug: cubic-dev
slug: cubic-dev-ai-preferences
source_date: '2026-11-09'
source_filename: cubic-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cubic.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: cubic\naid: cubic-dev\nurl: https://www.cubic.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: you grant cubic a non-exclusive, worldwide, royalty-free license to use, process, copy, analyze, evaluate,\n    and create derivative works from information from your use of the Service, including User Content, pull-request\n    information, review results, prompts, feedback, and related metadata, to operate, protect, evaluate, train,\n    fine-tune, and improve cubic\ntrain_genai:\n  stance: allowed\n  text: including AI systems used for code review, software development, security analysis,\
  \ and related developer\n    workflows.\nai_use:\n  stance: allowed\n  text: we may share User Content and/or User Data strictly as needed with third-party AI providers (e.g., OpenAI,\n    Anthropic). This information is used solely to provide requested AI services\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.cubic.dev/llms.txt\n  x-probed: https://www.cubic.dev\n"
source_yaml_url: https://artifacts.apis.io/cubic-dev/ai-preferences/cubic-dev-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from cubic's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Code Review
- Developer Tools
- GitHub
- Pull Requests
- MCP
- Analytics
---
