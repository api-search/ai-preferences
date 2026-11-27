---
api_specs:
- filename: api.json
  format: json
  label: Vocenya API
  slug: vocenya-api
  spec_type: OpenAPI
  url: https://vocenya.com/docs/api.json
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
    content_signals: true
    llms_txt_url: https://vocenya.com/llms.txt
    x-probed: https://vocenya.com
  train_ai:
    stance: prohibited
    text: we do not use your recordings, transcripts or messages to train third-party AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: vocenya-com
provenance_date: '2026-11-10'
provider_name: vocenya-com
provider_slug: vocenya-com
slug: vocenya-com-ai-preferences
source_date: '2026-11-10'
source_filename: vocenya-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://vocenya.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: vocenya-com\naid: vocenya-com\nurl: https://vocenya.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: we do not use your recordings, transcripts or messages to train third-party AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://vocenya.com/llms.txt\n  x-probed: https://vocenya.com\n"
source_yaml_url: https://artifacts.apis.io/vocenya-com/ai-preferences/vocenya-com-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from vocenya-com's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Communications
- Customer Service
- Automation
- Voice
---
