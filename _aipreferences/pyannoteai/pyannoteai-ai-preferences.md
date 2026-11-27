---
api_specs:
- filename: pyannoteai-media-api-openapi.yml
  format: yaml
  label: PyannoteAI Media API
  slug: pyannoteai-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pyannoteai/openapi/pyannoteai-media-api-openapi.yml
- filename: pyannoteai-streaming-api-openapi.yml
  format: yaml
  label: PyannoteAI Streaming API
  slug: pyannoteai-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pyannoteai/openapi/pyannoteai-streaming-api-openapi.yml
- filename: pyannoteai-jobs-api-openapi.yml
  format: yaml
  label: PyannoteAI Jobs API
  slug: pyannoteai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pyannoteai/openapi/pyannoteai-jobs-api-openapi.yml
- filename: pyannoteai-operations-api-openapi.yml
  format: yaml
  label: PyannoteAI Operations API
  slug: pyannoteai-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pyannoteai/openapi/pyannoteai-operations-api-openapi.yml
- filename: pyannoteai-test-api-openapi.yml
  format: yaml
  label: PyannoteAI Test API
  slug: pyannoteai-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pyannoteai/openapi/pyannoteai-test-api-openapi.yml
claim_count: 1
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
    content_signals: false
    llms_txt_url: https://www.pyannote.ai/llms.txt
    x-probed: https://pyannote.ai
  train_ai:
    stance: conditional
    text: The Company undertakes not to use any audio files or outputs that are processed or generated through the use of the Solution by the Customer for the purpose of training, improving, or developing the Company’s own algorithms, software, or artificial intelligence models, unless explicit consent has been given by the Customer.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: PyannoteAI
provenance_date: '2026-11-10'
provider_name: PyannoteAI
provider_slug: pyannoteai
slug: pyannoteai-ai-preferences
source_date: '2026-11-10'
source_filename: pyannoteai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pyannote.ai/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PyannoteAI\naid: pyannoteai\nurl: https://www.pyannote.ai/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: The Company undertakes not to use any audio files or outputs that are processed or generated through the\n    use of the Solution by the Customer for the purpose of training, improving, or developing the Company’s own\n    algorithms, software, or artificial intelligence models, unless explicit consent has been given by the Customer.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance:\
  \ unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.pyannote.ai/llms.txt\n  x-probed: https://pyannote.ai\n"
source_yaml_url: https://artifacts.apis.io/pyannoteai/ai-preferences/pyannoteai-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from PyannoteAI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Ai Data
- Speech Recognition
- Speaker Diarization
- Audio
- Voice AI
- Machine Learning
- Transcription
- Streaming
- Webhook
- Real-Time
- A2A
---
