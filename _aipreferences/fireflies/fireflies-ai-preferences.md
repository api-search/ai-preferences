---
api_specs:
- filename: fireflies-transcripts-api-openapi.yml
  format: yaml
  label: Fireflies.ai Transcripts API
  slug: fireflies-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fireflies/openapi/fireflies-transcripts-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Develop or use any applications or software that interact with our Services without our prior written consent;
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
    llms_txt_url: https://fireflies.ai/llms.txt
    x-probed: https://fireflies.ai
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: (ii) will not use your User Content to train, retrain, fine-tune or otherwise improve any generative artificial intelligence models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Fireflies.ai
provenance_date: '2026-11-09'
provider_name: Fireflies.ai
provider_slug: fireflies
slug: fireflies-ai-preferences
source_date: '2026-11-09'
source_filename: fireflies-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fireflies.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fireflies.ai\naid: fireflies\nurl: https://fireflies.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: (ii) will not use your User Content to train, retrain, fine-tune or otherwise improve any generative artificial\n    intelligence models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Develop or use any applications or software that interact with our Services without our prior written consent;\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://fireflies.ai/llms.txt\n  x-probed: https://fireflies.ai\n"
source_yaml_url: https://artifacts.apis.io/fireflies/ai-preferences/fireflies-ai-preferences.yml
stated_fields:
- train_genai
- agent_actions
summary_line: 2 quoted statements, read from Fireflies.ai's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Meeting Assistant
- Transcription
- Summary
- Action Items
- GraphQL
- Meetings
- Productivity
- Collaboration
- Conversation Intelligence
- A2A
---
