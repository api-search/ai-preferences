---
api_specs:
- filename: mindlogic-audio-api-openapi.yml
  format: yaml
  label: Mindlogic Audio API
  slug: mindlogic-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindlogic/openapi/mindlogic-audio-api-openapi.yml
- filename: mindlogic-credits-api-openapi.yml
  format: yaml
  label: Mindlogic Credits API
  slug: mindlogic-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindlogic/openapi/mindlogic-credits-api-openapi.yml
- filename: mindlogic-gateway-api-openapi.yml
  format: yaml
  label: Mindlogic Gateway API
  slug: mindlogic-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindlogic/openapi/mindlogic-gateway-api-openapi.yml
- filename: mindlogic-images-api-openapi.yml
  format: yaml
  label: Mindlogic Images API
  slug: mindlogic-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindlogic/openapi/mindlogic-images-api-openapi.yml
- filename: mindlogic-models-api-openapi.yml
  format: yaml
  label: Mindlogic Models API
  slug: mindlogic-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindlogic/openapi/mindlogic-models-api-openapi.yml
- filename: mindlogic-video-api-openapi.yml
  format: yaml
  label: Mindlogic Video API
  slug: mindlogic-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindlogic/openapi/mindlogic-video-api-openapi.yml
- filename: mindlogic-chat-completions-api-openapi.yml
  format: yaml
  label: Mindlogic Chat Completions API
  slug: mindlogic-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindlogic/openapi/mindlogic-chat-completions-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 기계적인 수단을 이용하여 자동 또는 반복적인 방법으로 하는 조작은 위 “통상의 방법” 에 의한 조작에 해당하지 않습니다.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: 개별이용자가 RAG와 데이터를 활용하여 직접 챗봇을 생성
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://mindlogic.ai/llms.txt
    x-probed: https://mindlogic.ai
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
name: Mindlogic
provenance_date: '2026-11-10'
provider_name: Mindlogic
provider_slug: mindlogic
slug: mindlogic-ai-preferences
source_date: '2026-11-10'
source_filename: mindlogic-ai-preferences.yml
source_heading: AI Preferences
source_page: https://factchat-public.s3.ap-northeast-2.amazonaws.com/public/pdf/ko_terms_of_service.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mindlogic\naid: mindlogic\nurl: https://factchat-public.s3.ap-northeast-2.amazonaws.com/public/pdf/ko_terms_of_service.pdf\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: 개별이용자가 RAG와 데이터를 활용하여 직접 챗봇을 생성\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 기계적인 수단을 이용하여 자동 또는 반복적인 방법으로 하는 조작은 위 “통상의 방법” 에 의한 조작에 해당하지 않습니다.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://mindlogic.ai/llms.txt\n  x-probed: https://mindlogic.ai\n"
source_yaml_url: https://artifacts.apis.io/mindlogic/ai-preferences/mindlogic-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Mindlogic's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Generative AI
- Conversational AI
- LLM Gateway
- Chatbots
- API Gateway
- South Korea
---
