---
api_specs:
- filename: glama-ai-openapi-generated.yml
  format: yaml
  label: Glama API
  slug: glama-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glama-ai/openapi/_ae-authored/glama-ai-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: circumvent authentication, rate limits, or access controls, including by scraping the Website to obtain data that the API would otherwise gate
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
    llms_txt_url: https://glama.ai/llms.txt
    x-probed: https://www.glama.ai
  train_ai:
    stance: prohibited
    text: Glama will not use your content to train AI models or for any purpose other than providing the service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Glama
provenance_date: '2026-11-09'
provider_name: Glama
provider_slug: glama-ai
slug: glama-ai-ai-preferences
source_date: '2026-11-09'
source_filename: glama-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://glama.ai/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Glama\naid: glama-ai\nurl: https://glama.ai/policies/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Glama will not use your content to train AI models or for any purpose other than providing the service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: circumvent authentication, rate limits, or access controls, including by scraping the Website to obtain\n    data that the API would otherwise gate\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://glama.ai/llms.txt\n  x-probed: https://www.glama.ai\n"
source_yaml_url: https://artifacts.apis.io/glama-ai/ai-preferences/glama-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Glama's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- MCP
- LLM Gateway
- MCP Gateway
- MCP Marketplace
- AI Workspace
- Multi-Provider
- OAuth
- Observability
- Authentication
---
