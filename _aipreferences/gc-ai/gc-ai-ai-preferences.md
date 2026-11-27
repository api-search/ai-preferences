---
api_specs:
- filename: gc-ai-chat-api-openapi.yml
  format: yaml
  label: GC AI Chat API
  slug: gc-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gc-ai/openapi/gc-ai-chat-api-openapi.yml
- filename: gc-ai-files-api-openapi.yml
  format: yaml
  label: GC AI Files API
  slug: gc-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gc-ai/openapi/gc-ai-files-api-openapi.yml
- filename: gc-ai-folders-api-openapi.yml
  format: yaml
  label: GC AI Folders API
  slug: gc-ai-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gc-ai/openapi/gc-ai-folders-api-openapi.yml
- filename: gc-ai-playbooks-api-openapi.yml
  format: yaml
  label: GC AI Playbooks API
  slug: gc-ai-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gc-ai/openapi/gc-ai-playbooks-api-openapi.yml
- filename: gc-ai-profiles-api-openapi.yml
  format: yaml
  label: GC AI Profiles API
  slug: gc-ai-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gc-ai/openapi/gc-ai-profiles-api-openapi.yml
- filename: gc-ai-projects-api-openapi.yml
  format: yaml
  label: GC AI Projects API
  slug: gc-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gc-ai/openapi/gc-ai-projects-api-openapi.yml
- filename: gc-ai-skills-api-openapi.yml
  format: yaml
  label: GC AI Skills API
  slug: gc-ai-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gc-ai/openapi/gc-ai-skills-api-openapi.yml
- filename: gc-ai-usage-api-openapi.yml
  format: yaml
  label: GC AI Usage API
  slug: gc-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gc-ai/openapi/gc-ai-usage-api-openapi.yml
- filename: gc-ai-utility-api-openapi.yml
  format: yaml
  label: GC AI Utility API
  slug: gc-ai-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gc-ai/openapi/gc-ai-utility-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Usage that GC AI reasonably determines to be excessive, automated, or abusive may be restricted or suspended immediately upon notice to Customer.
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
    content_signals: false
    llms_txt_url: https://gc.ai/llms.txt
    x-probed: https://gc.ai
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: GC AI will not use Customer Data to train generative artificial intelligence models (including large language models).
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: GC AI
provenance_date: '2026-11-09'
provider_name: GC AI
provider_slug: gc-ai
slug: gc-ai-ai-preferences
source_date: '2026-11-09'
source_filename: gc-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gc.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: GC AI\naid: gc-ai\nurl: https://gc.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: GC AI will not use Customer Data to train generative artificial intelligence models (including large language\n    models).\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Usage that GC AI reasonably determines to be excessive, automated, or abusive may be restricted or suspended\n    immediately upon notice to Customer.\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://gc.ai/llms.txt\n  x-probed: https://gc.ai\n"
source_yaml_url: https://artifacts.apis.io/gc-ai/ai-preferences/gc-ai-ai-preferences.yml
stated_fields:
- train_genai
- agent_actions
summary_line: 2 quoted statements, read from GC AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Legal
- Legal AI
- Contracts
- In-House Counsel
- Artificial Intelligence
- Document Review
- Enterprise
- MCP
---
