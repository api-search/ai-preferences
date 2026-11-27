---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated means to access, scrape, or extract data from the Service except as expressly permitted by us in writing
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
    x-probed: https://cignara.com
  train_ai:
    stance: prohibited
    text: We do not use Your Content to train foundation or third-party large language models
  train_genai:
    stance: prohibited
    text: We do not use Your Content to train foundation or third-party large language models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cignara
provenance_date: '2026-11-09'
provider_name: Cignara
provider_slug: cignara
slug: cignara-ai-preferences
source_date: '2026-11-09'
source_filename: cignara-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cignara.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cignara\naid: cignara\nurl: https://cignara.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Your Content to train foundation or third-party large language models\ntrain_genai:\n  stance: prohibited\n  text: We do not use Your Content to train foundation or third-party large language models\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated means to access, scrape, or extract data from the Service except as expressly permitted\n    by us in writing\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://cignara.com\n"
source_yaml_url: https://artifacts.apis.io/cignara/ai-preferences/cignara-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Cignara's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Conversational AI
- Customer Service
- Voice Agents
- Chat Agents
- Contact Center
- Enterprise AI
- AI Agents
---
