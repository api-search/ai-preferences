---
api_specs:
- filename: corti-transcribe-asyncapi.json
  format: json
  label: Corti Speech to Text API
  slug: corti-speech-to-text-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/corti/asyncapi/corti-transcribe-asyncapi.json
- filename: corti-stream-asyncapi.json
  format: json
  label: Corti Ambient Documentation API
  slug: corti-ambient-documentation-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/corti/asyncapi/corti-stream-asyncapi.json
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not use automated means, including spiders, robots, crawlers, data mining tools, or the like to download or scrape data from the Website, directly or indirectly, except for Internet search engines (e.g., Google) and non-commercial public archives (e.g., archive.org) that comply with our robots.txt file;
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
    llms_txt_url: https://corti.ai/llms.txt
    x-probed: https://www.corti.ai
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
name: Corti
provenance_date: '2026-11-09'
provider_name: Corti
provider_slug: corti
slug: corti-ai-preferences
source_date: '2026-11-09'
source_filename: corti-ai-preferences.yml
source_heading: AI Preferences
source_page: https://corti.ai/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Corti\naid: corti\nurl: https://corti.ai/legal/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not use automated means, including spiders, robots, crawlers, data mining tools, or the like to\n    download or scrape data from the Website, directly or indirectly, except for Internet search engines (e.g.,\n    Google) and non-commercial public archives (e.g., archive.org)\
  \ that comply with our robots.txt file;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://corti.ai/llms.txt\n  x-probed: https://www.corti.ai\n"
source_yaml_url: https://artifacts.apis.io/corti/ai-preferences/corti-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Corti's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health
- Healthcare
- Artificial Intelligence
- Speech-to-Text
- Medical Coding
- Clinical Documentation
- Agents
- Machine Learning
- Real-Time
---
