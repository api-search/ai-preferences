---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automated tools (e.g., robots, spiders) to access the Sites or Site Content, except as expressly permitted
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: route calls through the MindsHub model router , which sends your requests to third-party model providers we use to fulfill them.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://mindshub.ai/llms.txt
    x-probed: https://mindshub.ai
  train_ai:
    stance: prohibited
    text: We do not train on Your Content. We do not use Your Content to train our own or third parties’ AI models
  train_genai:
    stance: prohibited
    text: We do not use Your Content to train our own or third parties’ AI models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MindsDB
provenance_date: '2026-11-10'
provider_name: MindsDB
provider_slug: mindsdb
slug: mindsdb-ai-preferences
source_date: '2026-11-10'
source_filename: mindsdb-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mindshub.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MindsDB\naid: mindsdb\nurl: https://mindshub.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not train on Your Content. We do not use Your Content to train our own or third parties’ AI models\ntrain_genai:\n  stance: prohibited\n  text: We do not use Your Content to train our own or third parties’ AI models\nai_use:\n  stance: conditional\n  text: route calls through the MindsHub model router , which sends your requests to third-party model providers\n    we use to fulfill them.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: use automated tools (e.g., robots, spiders) to access the Sites or Site Content, except as expressly permitted\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://mindshub.ai/llms.txt\n  x-probed: https://mindshub.ai\n"
source_yaml_url: https://artifacts.apis.io/mindsdb/ai-preferences/mindsdb-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from MindsDB's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- AI Agents
- Data
- Database
- SQL
- Knowledge Base
- MCP
- Open Source
---
