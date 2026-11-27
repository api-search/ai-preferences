---
api_specs:
- filename: kugelaudio-dictionaries-api-openapi.yml
  format: yaml
  label: KugelAudio Dictionaries API
  slug: kugelaudio-dictionaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugelaudio/openapi/kugelaudio-dictionaries-api-openapi.yml
- filename: kugelaudio-models-api-openapi.yml
  format: yaml
  label: KugelAudio Models API
  slug: kugelaudio-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugelaudio/openapi/kugelaudio-models-api-openapi.yml
- filename: kugelaudio-voices-api-openapi.yml
  format: yaml
  label: KugelAudio Voices API
  slug: kugelaudio-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugelaudio/openapi/kugelaudio-voices-api-openapi.yml
- filename: kugelaudio-elevenlabs-compatible-api-openapi.yml
  format: yaml
  label: KugelAudio ElevenLabs compatible API
  slug: kugelaudio-elevenlabs-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugelaudio/openapi/kugelaudio-elevenlabs-compatible-api-openapi.yml
- filename: kugelaudio-projects-api-openapi.yml
  format: yaml
  label: KugelAudio Projects API
  slug: kugelaudio-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugelaudio/openapi/kugelaudio-projects-api-openapi.yml
- filename: kugelaudio-text-to-speech-api-openapi.yml
  format: yaml
  label: KugelAudio Text to Speech API
  slug: kugelaudio-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugelaudio/openapi/kugelaudio-text-to-speech-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by bots or automated means are not permitted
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
    llms_txt_url: https://www.kugelaudio.com/llms.txt
    x-probed: https://www.kugelaudio.com
  train_ai:
    stance: prohibited
    text: Customer content is not used to train general or customer-specific AI models unless the user gives separate express consent.
  train_genai:
    stance: prohibited
    text: Customer content is not used to train general or customer-specific AI models unless the user gives separate express consent.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: KugelAudio
provenance_date: '2026-11-09'
provider_name: KugelAudio
provider_slug: kugelaudio
slug: kugelaudio-ai-preferences
source_date: '2026-11-09'
source_filename: kugelaudio-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.kugelaudio.com/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: KugelAudio\naid: kugelaudio\nurl: https://www.kugelaudio.com/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Customer content is not used to train general or customer-specific AI models unless the user gives separate\n    express consent.\ntrain_genai:\n  stance: prohibited\n  text: Customer content is not used to train general or customer-specific AI models unless the user gives separate\n    express consent.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by bots or automated means are not permitted\nagent_actions:\n\
  \  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.kugelaudio.com/llms.txt\n  x-probed: https://www.kugelaudio.com\n"
source_yaml_url: https://artifacts.apis.io/kugelaudio/ai-preferences/kugelaudio-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
summary_line: 3 quoted statements, read from KugelAudio's own page on 2026-11-09.
synthetic: false
tags:
- Voice
- Text-to-Speech
- Speech Synthesis
- Voice AI
- Voice Cloning
- Audio
- Artificial Intelligence
- Machine Learning
- Streaming
- Real-Time
- Conversational AI
- Europe
- Data Sovereignty
- GDPR
- Company
---
