---
api_specs:
- filename: sarvam-pronunciationdictionary-api-openapi.yml
  format: yaml
  label: Sarvam Pronunciation Dictionary API
  slug: sarvam-pronunciationdictionary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarvam/openapi/sarvam-pronunciationdictionary-api-openapi.yml
- filename: sarvam-speechtotextjob-api-openapi.yml
  format: yaml
  label: Sarvam Speech To Text Job API
  slug: sarvam-speechtotextjob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarvam/openapi/sarvam-speechtotextjob-api-openapi.yml
- filename: sarvam-speechtotexttranslatejob-api-openapi.yml
  format: yaml
  label: Sarvam Speech To Text Translate Job API
  slug: sarvam-speechtotexttranslatejob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarvam/openapi/sarvam-speechtotexttranslatejob-api-openapi.yml
- filename: sarvam-text-api-openapi.yml
  format: yaml
  label: Sarvam Text API
  slug: sarvam-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarvam/openapi/sarvam-text-api-openapi.yml
- filename: sarvam-chat-completions-api-openapi.yml
  format: yaml
  label: Sarvam Chat Completions API
  slug: sarvam-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarvam/openapi/sarvam-chat-completions-api-openapi.yml
- filename: sarvam-document-intelligence-api-openapi.yml
  format: yaml
  label: Sarvam Document Intelligence API
  slug: sarvam-document-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarvam/openapi/sarvam-document-intelligence-api-openapi.yml
- filename: sarvam-speech-to-text-api-openapi.yml
  format: yaml
  label: Sarvam Speech To Text API
  slug: sarvam-speech-to-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarvam/openapi/sarvam-speech-to-text-api-openapi.yml
- filename: sarvam-text-to-speech-api-openapi.yml
  format: yaml
  label: Sarvam Text To Speech API
  slug: sarvam-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarvam/openapi/sarvam-text-to-speech-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or attempt to access the Offerings by any means other than the interface we provide or authorise
  agent_onboarding:
    stance: prohibited
    text: creating accounts in bulk or by automated means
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
    llms_txt_url: https://www.sarvam.ai/llms.txt
    x-probed: https://www.sarvam.ai
  train_ai:
    stance: prohibited
    text: to directly or indirectly develop, train, test, fine-tune or otherwise improve any machine learning algorithm or artificial intelligence system
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sarvam
provenance_date: '2026-11-10'
provider_name: Sarvam
provider_slug: sarvam
slug: sarvam-ai-preferences
source_date: '2026-11-10'
source_filename: sarvam-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sarvam.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sarvam\naid: sarvam\nurl: https://www.sarvam.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: to directly or indirectly develop, train, test, fine-tune or otherwise improve any machine learning algorithm\n    or artificial intelligence system\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating accounts in bulk or by automated means\nagent_actions:\n  stance: prohibited\n  text: access or attempt to access the Offerings by any means other than the interface we provide or\
  \ authorise\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.sarvam.ai/llms.txt\n  x-probed: https://www.sarvam.ai\n"
source_yaml_url: https://artifacts.apis.io/sarvam/ai-preferences/sarvam-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Sarvam's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Speech-to-Text
- Text-to-Speech
- Translation
- LLM
- Document Intelligence
- Indian Languages
- Voice
- Real-Time
---
