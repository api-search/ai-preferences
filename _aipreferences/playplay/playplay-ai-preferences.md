---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access the Website, the Services, the Platform, or PlayPlay Content for any purpose, including monitoring or copying any of the material on the Website;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Some features on the Platform are powered by AI using third-party providers.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://playplay.com
  train_ai:
    stance: prohibited
    text: PlayPlay does not use Customer’s data and Customer Content or permit others to use them to train the machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: PlayPlay
provenance_date: '2026-11-10'
provider_name: PlayPlay
provider_slug: playplay
slug: playplay-ai-preferences
source_date: '2026-11-10'
source_filename: playplay-ai-preferences.yml
source_heading: AI Preferences
source_page: https://playplay.com/legal-information
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PlayPlay\naid: playplay\nurl: https://playplay.com/legal-information\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: PlayPlay does not use Customer’s data and Customer Content or permit others to use them to train the machine\n    learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Some features on the Platform are powered by AI using third-party providers.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means\
  \ to access the Website, the Services,\n    the Platform, or PlayPlay Content for any purpose, including monitoring or copying any of the material on the\n    Website;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://playplay.com\n"
source_yaml_url: https://artifacts.apis.io/playplay/ai-preferences/playplay-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from PlayPlay's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Video
- Video Creation
- Content Creation
- Marketing
- Media
- Software-as-a-Service
- Artificial Intelligence
- No-Code
---
