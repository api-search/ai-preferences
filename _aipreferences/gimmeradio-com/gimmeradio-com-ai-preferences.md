---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: No Agent may access, use, or interact with Services unless, at all times, it identifies itself and operates in strict accordance with the requirements in subsection 4 below.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: We reserve the right to utilize artificial intelligence
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://gimmeradio.com
  train_ai:
    stance: allowed
    text: Your interactions with our AI tools, chatbots, and both human and AI agents may be recorded, monitored, transcribed, and analyzed for quality assurance, training of the AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Gimme Media
provenance_date: '2026-11-09'
provider_name: Gimme Media
provider_slug: gimmeradio-com
slug: gimmeradio-com-ai-preferences
source_date: '2026-11-09'
source_filename: gimmeradio-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gimmemetal.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Gimme Media\naid: gimmeradio-com\nurl: https://gimmemetal.com/policies/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: Your interactions with our AI tools, chatbots, and both human and AI agents may be recorded, monitored,\n    transcribed, and analyzed for quality assurance, training of the AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We reserve the right to utilize artificial intelligence\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: No Agent may access,\
  \ use, or interact with Services unless, at all times, it identifies itself and operates\n    in strict accordance with the requirements in subsection 4 below.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://gimmeradio.com\n"
source_yaml_url: https://artifacts.apis.io/gimmeradio-com/ai-preferences/gimmeradio-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Gimme Media's own page on 2026-11-09.
synthetic: false
tags:
- Vinyl
- Metal Music
- Collection
- Vinyl Club
- Bundles
---
