---
claim_count: 2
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
    stance: allowed
    text: The Company employs automated algorithms using machine learning and artificial intelligence to transcribe audio and video recordings uploaded by you, the user.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://justicetext.com
  train_ai:
    stance: allowed
    text: The System may be implemented using machine learning systems with features and implementations designed to generate statistics, calibrate data models, and improve algorithms in the course of processing User Content and Usage Data
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: JusticeText
provenance_date: '2026-11-09'
provider_name: JusticeText
provider_slug: justicetext
slug: justicetext-ai-preferences
source_date: '2026-11-09'
source_filename: justicetext-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.justicetext.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: JusticeText\naid: justicetext\nurl: https://www.justicetext.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: The System may be implemented using machine learning systems with features and implementations designed\n    to generate statistics, calibrate data models, and improve algorithms in the course of processing User Content\n    and Usage Data\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Company employs automated algorithms using machine learning and artificial intelligence to transcribe\n    audio and video recordings uploaded\
  \ by you, the user.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://justicetext.com\n"
source_yaml_url: https://artifacts.apis.io/justicetext/ai-preferences/justicetext-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from JusticeText's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Legal
- Legal Tech
- Criminal Justice
- Evidence Management
- Transcription
- Artificial Intelligence
- Public Defenders
---
