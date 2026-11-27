---
api_specs:
- filename: langbly-com-translation-api-openapi.yml
  format: yaml
  label: langbly-com Translation API
  slug: langbly-com-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbly-com/openapi/langbly-com-translation-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are responsible for reviewing the client name, redirect destination, requested access, and each host's own terms and privacy practices.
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
    content_signals: true
    llms_txt_url: https://langbly.com/llms.txt
    x-probed: https://langbly.com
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
name: langbly-com
provenance_date: '2026-11-09'
provider_name: langbly-com
provider_slug: langbly-com
slug: langbly-com-ai-preferences
source_date: '2026-11-09'
source_filename: langbly-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://langbly.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: langbly-com\naid: langbly-com\nurl: https://langbly.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You are responsible for reviewing the client name, redirect destination, requested access, and each host's\n    own terms and privacy practices.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://langbly.com/llms.txt\n  x-probed: https://langbly.com\n"
source_yaml_url: https://artifacts.apis.io/langbly-com/ai-preferences/langbly-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from langbly-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Translation
- Localization
- Software-as-a-Service
- Machine Learning
---
