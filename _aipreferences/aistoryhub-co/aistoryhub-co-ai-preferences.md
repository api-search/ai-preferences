---
api_specs:
- filename: aistoryhub-co-account-api-openapi.yml
  format: yaml
  label: AIStoryHub Account API
  slug: aistoryhub-co-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aistoryhub-co/openapi/aistoryhub-co-account-api-openapi.yml
- filename: aistoryhub-co-ai-api-openapi.yml
  format: yaml
  label: AIStoryHub AI API
  slug: aistoryhub-co-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aistoryhub-co/openapi/aistoryhub-co-ai-api-openapi.yml
- filename: aistoryhub-co-chapters-api-openapi.yml
  format: yaml
  label: AIStoryHub Chapters API
  slug: aistoryhub-co-chapters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aistoryhub-co/openapi/aistoryhub-co-chapters-api-openapi.yml
- filename: aistoryhub-co-memory-api-openapi.yml
  format: yaml
  label: AIStoryHub Memory API
  slug: aistoryhub-co-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aistoryhub-co/openapi/aistoryhub-co-memory-api-openapi.yml
- filename: aistoryhub-co-rules-api-openapi.yml
  format: yaml
  label: AIStoryHub Rules API
  slug: aistoryhub-co-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aistoryhub-co/openapi/aistoryhub-co-rules-api-openapi.yml
- filename: aistoryhub-co-skills-api-openapi.yml
  format: yaml
  label: AIStoryHub Skills API
  slug: aistoryhub-co-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aistoryhub-co/openapi/aistoryhub-co-skills-api-openapi.yml
- filename: aistoryhub-co-stories-api-openapi.yml
  format: yaml
  label: AIStoryHub Stories API
  slug: aistoryhub-co-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aistoryhub-co/openapi/aistoryhub-co-stories-api-openapi.yml
- filename: aistoryhub-co-voice-api-openapi.yml
  format: yaml
  label: AIStoryHub Voice API
  slug: aistoryhub-co-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aistoryhub-co/openapi/aistoryhub-co-voice-api-openapi.yml
- filename: aistoryhub-co-world-api-openapi.yml
  format: yaml
  label: AIStoryHub World API
  slug: aistoryhub-co-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aistoryhub-co/openapi/aistoryhub-co-world-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Please don't use the API to place unreasonable load on the platform, to reach accounts or data that aren't yours, or to bulk-extract our content to build a competing service.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: We only need permission to store and process your content to provide our services (like saving your drafts and running our AI).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://aistoryhub.co/llms.txt
    x-probed: https://aistoryhub.co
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
name: AIStoryHub
provenance_date: '2026-11-09'
provider_name: AIStoryHub
provider_slug: aistoryhub-co
slug: aistoryhub-co-ai-preferences
source_date: '2026-11-09'
source_filename: aistoryhub-co-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aistoryhub.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AIStoryHub\naid: aistoryhub-co\nurl: https://aistoryhub.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: We only need permission to store and process your content to provide our services (like saving your drafts\n    and running our AI).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Please don't use the API to place unreasonable load on the platform, to reach accounts or data that aren't\n    yours, or to bulk-extract our content to\
  \ build a competing service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://aistoryhub.co/llms.txt\n  x-probed: https://aistoryhub.co\n"
source_yaml_url: https://artifacts.apis.io/aistoryhub-co/ai-preferences/aistoryhub-co-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from AIStoryHub's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Writing
- Fiction
- Platform
- Free
---
