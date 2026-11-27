---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: abuse of the export system such as automated scraping or treating it as an API is prohibited.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Gyroscope uses AI models to provide summaries, reports, chat-based coaching, and health suggestions.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://gyrosco.pe/llms.txt
    x-probed: https://gyrosco.pe
  train_ai:
    stance: prohibited
    text: We only work with models and providers that do not train on your data or keep it long term.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Gyroscope
provenance_date: '2026-11-09'
provider_name: Gyroscope
provider_slug: gyroscope
slug: gyroscope-ai-preferences
source_date: '2026-11-09'
source_filename: gyroscope-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gyrosco.pe/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Gyroscope\naid: gyroscope\nurl: https://gyrosco.pe/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We only work with models and providers that do not train on your data or keep it long term.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Gyroscope uses AI models to provide summaries, reports, chat-based coaching, and health suggestions.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: abuse of the export system such as automated scraping or treating it as an API is prohibited.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://gyrosco.pe/llms.txt\n  x-probed: https://gyrosco.pe\n"
source_yaml_url: https://artifacts.apis.io/gyroscope/ai-preferences/gyroscope-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Gyroscope's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health
- Tracking
- Artificial Intelligence
- Wellness
---
