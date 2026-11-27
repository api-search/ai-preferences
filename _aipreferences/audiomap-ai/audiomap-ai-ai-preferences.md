---
api_specs:
- filename: audiomap-ai-ask-api-openapi.yml
  format: yaml
  label: AudioMap Ask API
  slug: audiomap-ai-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiomap-ai/openapi/audiomap-ai-ask-api-openapi.yml
- filename: audiomap-ai-content-api-openapi.yml
  format: yaml
  label: AudioMap Content API
  slug: audiomap-ai-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiomap-ai/openapi/audiomap-ai-content-api-openapi.yml
- filename: audiomap-ai-deliverables-api-openapi.yml
  format: yaml
  label: AudioMap Deliverables API
  slug: audiomap-ai-deliverables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiomap-ai/openapi/audiomap-ai-deliverables-api-openapi.yml
- filename: audiomap-ai-notes-api-openapi.yml
  format: yaml
  label: AudioMap Notes API
  slug: audiomap-ai-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audiomap-ai/openapi/audiomap-ai-notes-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: No intentes eludir, hacer scraping masivo ni revertir la ingeniería del servicio.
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
    llms_txt_url: https://audiomap.ai/llms.txt
    x-probed: https://audiomap.ai
  train_ai:
    stance: prohibited
    text: Tu audio nunca se usa para entrenar modelos de IA , ni los nuestros ni los de terceros.
  train_genai:
    stance: prohibited
    text: Tu audio nunca se usa para entrenar modelos de IA , ni los nuestros ni los de terceros.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AudioMap
provenance_date: '2026-11-09'
provider_name: AudioMap
provider_slug: audiomap-ai
slug: audiomap-ai-ai-preferences
source_date: '2026-11-09'
source_filename: audiomap-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://audiomap.ai/es/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AudioMap\naid: audiomap-ai\nurl: https://audiomap.ai/es/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Tu audio nunca se usa para entrenar modelos de IA , ni los nuestros ni los de terceros.\ntrain_genai:\n  stance: prohibited\n  text: Tu audio nunca se usa para entrenar modelos de IA , ni los nuestros ni los de terceros.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: No intentes eludir, hacer scraping masivo ni revertir la ingeniería del servicio.\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://audiomap.ai/llms.txt\n  x-probed: https://audiomap.ai\n"
source_yaml_url: https://artifacts.apis.io/audiomap-ai/ai-preferences/audiomap-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from AudioMap's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Transcription
- Audio
- Meeting Notes
- Europe
---
