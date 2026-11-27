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
    stance: conditional
    text: Dremio Cloud contains optional generative artificial intelligence features that Customer may choose to enable (through a feature toggle in the Preferences section of Customer’s Sonar Project )
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.dremio.com/llms.txt
    x-probed: https://www.dremio.com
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
name: Dremio
provenance_date: '2026-11-09'
provider_name: Dremio
provider_slug: dremio
slug: dremio-ai-preferences
source_date: '2026-11-09'
source_filename: dremio-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.dremio.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dremio\naid: dremio\nurl: https://www.dremio.com/legal/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Dremio Cloud contains optional generative artificial intelligence features that Customer may choose to enable\n    (through a feature toggle in the Preferences section of Customer’s Sonar Project )\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.dremio.com/llms.txt\n  x-probed: https://www.dremio.com\n"
source_yaml_url: https://artifacts.apis.io/dremio/ai-preferences/dremio-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Dremio's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data Lakehouse
- Analytics
- SQL Query Engine
- Apache Iceberg
- Apache Arrow
- Data Catalog
- Semantic Layer
- AI Agents
- MCP
---
