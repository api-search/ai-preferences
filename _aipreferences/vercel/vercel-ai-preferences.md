---
api_specs:
- filename: vercel-webhooks-asyncapi.yml
  format: yaml
  label: Vercel Webhooks
  slug: vercel-webhooks
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/vercel/refs/heads/main/asyncapi/vercel-webhooks-asyncapi.yml
- filename: vercel-chats-api-openapi.yml
  format: yaml
  label: Vercel Chats API
  slug: vercel-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vercel/openapi/vercel-chats-api-openapi.yml
- filename: vercel-embeddings-api-openapi.yml
  format: yaml
  label: Vercel Embeddings API
  slug: vercel-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vercel/openapi/vercel-embeddings-api-openapi.yml
- filename: vercel-models-api-openapi.yml
  format: yaml
  label: Vercel Models API
  slug: vercel-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vercel/openapi/vercel-models-api-openapi.yml
- filename: vercel-perimeters-api-openapi.yml
  format: yaml
  label: Vercel Perimeters API
  slug: vercel-perimeters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vercel/openapi/vercel-perimeters-api-openapi.yml
- filename: vercel-chat-completions-api-openapi.yml
  format: yaml
  label: Vercel Chat Completions API
  slug: vercel-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vercel/openapi/vercel-chat-completions-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: your settings determine the level of autonomous actions the AI Functionality may take on your behalf.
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
    llms_txt_url: https://vercel.com/llms.txt
    x-probed: https://www.vercel.com
  train_ai:
    stance: conditional
    text: if you are on a Hobby plan or trial Pro plan, you agree that we may use Your Content to train our artificial intelligence
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Vercel
provenance_date: '2026-11-10'
provider_name: Vercel
provider_slug: vercel
slug: vercel-ai-preferences
source_date: '2026-11-10'
source_filename: vercel-ai-preferences.yml
source_heading: AI Preferences
source_page: https://vercel.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vercel\naid: vercel\nurl: https://vercel.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: if you are on a Hobby plan or trial Pro plan, you agree that we may use Your Content to train our artificial\n    intelligence\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: your settings determine the level of autonomous actions the AI Functionality may take on your behalf.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n \
  \ aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://vercel.com/llms.txt\n  x-probed: https://www.vercel.com\n"
source_yaml_url: https://artifacts.apis.io/vercel/ai-preferences/vercel-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Vercel's own page on 2026-11-10.
synthetic: false
tags:
- AI Gateway
- Gateways
- Observability
- Webhook
- Serverless
- Hosting
- Deployment
---
