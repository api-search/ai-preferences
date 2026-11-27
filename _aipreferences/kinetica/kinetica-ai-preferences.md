---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using any automated system, including without limitation "robots," "spiders," "offline readers," etc., to access the Website in a manner that sends more request messages to Kinetica servers than a human can reasonably produce in the same period of time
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
    llms_txt_url: https://www.kinetica.com/llms.txt
    x-probed: https://www.kinetica.com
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
name: Kinetica
provenance_date: '2026-11-09'
provider_name: Kinetica
provider_slug: kinetica
slug: kinetica-ai-preferences
source_date: '2026-11-09'
source_filename: kinetica-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.kinetica.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kinetica\naid: kinetica\nurl: https://www.kinetica.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using any automated system, including without limitation \"robots,\" \"spiders,\" \"offline readers,\" etc., to\n    access the Website in a manner that sends more request messages to Kinetica servers than a human can reasonably\n    produce in the same period of time\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.kinetica.com/llms.txt\n  x-probed: https://www.kinetica.com\n"
source_yaml_url: https://artifacts.apis.io/kinetica/ai-preferences/kinetica-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Kinetica's own page on 2026-11-09.
synthetic: false
tags:
- Database
- Analytics
- gpu-acceleration
- Real-Time Analytics
- Vector Search
- Graph Analytics
- Geospatial
- Time Series
- SQL
- Streaming
- Data Infrastructure
- MCP
- Agent-Native
- RAG
- A2A
---
