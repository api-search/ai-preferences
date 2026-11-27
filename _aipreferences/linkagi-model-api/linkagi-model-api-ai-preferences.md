---
api_specs:
- filename: linkagi-model-api-anthropic-style-route-api-openapi.yml
  format: yaml
  label: LinkAGI Model API Anthropic-style route API
  slug: linkagi-model-api-anthropic-style-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkagi-model-api/openapi/linkagi-model-api-anthropic-style-route-api-openapi.yml
- filename: linkagi-model-api-discovery-api-openapi.yml
  format: yaml
  label: LinkAGI Model API Discovery API
  slug: linkagi-model-api-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkagi-model-api/openapi/linkagi-model-api-discovery-api-openapi.yml
- filename: linkagi-model-api-gemini-style-route-api-openapi.yml
  format: yaml
  label: LinkAGI Model API Gemini-style route API
  slug: linkagi-model-api-gemini-style-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkagi-model-api/openapi/linkagi-model-api-gemini-style-route-api-openapi.yml
- filename: linkagi-model-api-openai-compatible-api-openapi.yml
  format: yaml
  label: LinkAGI Model API OpenAI compatible API
  slug: linkagi-model-api-openai-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkagi-model-api/openapi/linkagi-model-api-openai-compatible-api-openapi.yml
- filename: linkagi-model-api-public-metadata-api-openapi.yml
  format: yaml
  label: LinkAGI Model API Public metadata API
  slug: linkagi-model-api-public-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkagi-model-api/openapi/linkagi-model-api-public-metadata-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 不得以自动化方式批量注册、滥用优惠、规避限额或影响其他用户正常使用。
  agent_onboarding:
    stance: prohibited
    text: 不得以自动化方式批量注册
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: 为完成调用，请求会被转发至用户选择的模型渠道或上游服务。
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.linktoagi.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: LinkAGI Model API
provenance_date: '2026-11-09'
provider_name: LinkAGI Model API
provider_slug: linkagi-model-api
slug: linkagi-model-api-ai-preferences
source_date: '2026-11-09'
source_filename: linkagi-model-api-ai-preferences.yml
source_heading: AI Preferences
source_page: https://api.linktoagi.com/user-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LinkAGI Model API\naid: linkagi-model-api\nurl: https://api.linktoagi.com/user-agreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: 为完成调用，请求会被转发至用户选择的模型渠道或上游服务。\nagent_onboarding:\n  stance: prohibited\n  text: 不得以自动化方式批量注册\nagent_actions:\n  stance: prohibited\n  text: 不得以自动化方式批量注册、滥用优惠、规避限额或影响其他用户正常使用。\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.linktoagi.com\n"
source_yaml_url: https://artifacts.apis.io/linkagi-model-api/ai-preferences/linkagi-model-api-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from LinkAGI Model API's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- LLM
- AI API Gateway
- Relay
- OpenAI-Compatible
- Anthropic Compatible
- Gemini-compatible
- Developer Tools
- CLI coding agents
- Model Routing
- China
---
