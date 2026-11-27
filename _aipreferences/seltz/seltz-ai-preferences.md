---
api_specs:
- filename: seltz-answer-api-openapi.yml
  format: yaml
  label: Seltz Answer API
  slug: seltz-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seltz/openapi/seltz-answer-api-openapi.yml
- filename: seltz-search-api-openapi.yml
  format: yaml
  label: Seltz Search API
  slug: seltz-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seltz/openapi/seltz-search-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (v) use any automated or programmatic method to extract data or output from the Platform, including scraping, web harvesting, or web data extraction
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
    llms_txt_url: https://docs.seltz.ai/llms.txt
    x-probed: https://www.seltz.ai
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: Seltz will not use your User Input to train any generative AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Seltz
provenance_date: '2026-11-10'
provider_name: Seltz
provider_slug: seltz
slug: seltz-ai-preferences
source_date: '2026-11-10'
source_filename: seltz-ai-preferences.yml
source_heading: AI Preferences
source_page: https://seltz.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Seltz\naid: seltz\nurl: https://seltz.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: Seltz will not use your User Input to train any generative AI models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (v) use any automated or programmatic method to extract data or output from the Platform, including scraping,\n    web harvesting, or web data extraction\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://docs.seltz.ai/llms.txt\n  x-probed: https://www.seltz.ai\n"
source_yaml_url: https://artifacts.apis.io/seltz/ai-preferences/seltz-ai-preferences.yml
stated_fields:
- train_genai
- agent_actions
summary_line: 2 quoted statements, read from Seltz's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Web Search
- AI Infrastructure
- Retrieval
- RAG
- Agents
- LLM
- Knowledge API
- Developer Tools
- MCP
---
