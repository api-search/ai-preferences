---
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
    stance: allowed
    text: AI features (board generation, image conversion, the Claude co-editor) send only the content you explicitly submit to an AI model for processing
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://noddle.dev/llms.txt
    x-probed: https://noddle.dev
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
name: noddle-dev
provenance_date: '2026-11-10'
provider_name: noddle-dev
provider_slug: noddle-dev
slug: noddle-dev-ai-preferences
source_date: '2026-11-10'
source_filename: noddle-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://noddle.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: noddle-dev\naid: noddle-dev\nurl: https://noddle.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: AI features (board generation, image conversion, the Claude co-editor) send only the content you explicitly\n    submit to an AI model for processing\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://noddle.dev/llms.txt\n  x-probed: https://noddle.dev\n"
source_yaml_url: https://artifacts.apis.io/noddle-dev/ai-preferences/noddle-dev-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from noddle-dev's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Developer Platform
- API Management
- Web Development
- Cloud Services
---
