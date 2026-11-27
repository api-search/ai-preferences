---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access or search the Website or Content or download Content from the Website through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like)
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
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.nstream.io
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
name: Nstream
provenance_date: '2026-11-10'
provider_name: Nstream
provider_slug: nstream
slug: nstream-ai-preferences
source_date: '2026-11-10'
source_filename: nstream-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nstream.io/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nstream\naid: nstream\nurl: https://www.nstream.io/terms-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access or search the Website or Content or download Content from the Website through the use\n    of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining\n    tools or the like)\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.nstream.io\n"
source_yaml_url: https://artifacts.apis.io/nstream/ai-preferences/nstream-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Nstream's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Streaming
- Real-Time
- Event Streaming
- Stateful Services
- Streaming APIs
- Data Connectors
- Open Source
- WebSocket
- SwimOS
---
