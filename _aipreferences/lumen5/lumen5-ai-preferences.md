---
api_specs:
- filename: lumen5-video-creation-api-openapi.yml
  format: yaml
  label: Lumen5 Video Creation API
  slug: lumen5-video-creation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumen5/openapi/lumen5-video-creation-api-openapi.yml
claim_count: 3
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
    stance: conditional
    text: By using the AI functionalities, you grant Lumen5 a limited, non-exclusive license to access, reproduce, distribute, and display the AI-generated content solely for the purpose of providing the Service.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://lumen5.com/llms.txt
    x-probed: https://lumen5.com
  train_ai:
    stance: conditional
    text: we may use your User Content to help train our AI models.
  train_genai:
    stance: conditional
    text: we may use your User Content to help train our AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Lumen5
provenance_date: '2026-11-09'
provider_name: Lumen5
provider_slug: lumen5
slug: lumen5-ai-preferences
source_date: '2026-11-09'
source_filename: lumen5-ai-preferences.yml
source_heading: AI Preferences
source_page: https://lumen5.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Lumen5\naid: lumen5\nurl: https://lumen5.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: we may use your User Content to help train our AI models.\ntrain_genai:\n  stance: conditional\n  text: we may use your User Content to help train our AI models.\nai_use:\n  stance: conditional\n  text: By using the AI functionalities, you grant Lumen5 a limited, non-exclusive license to access, reproduce,\n    distribute, and display the AI-generated content solely for the purpose of providing the Service.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://lumen5.com/llms.txt\n  x-probed: https://lumen5.com\n"
source_yaml_url: https://artifacts.apis.io/lumen5/ai-preferences/lumen5-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Lumen5's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
