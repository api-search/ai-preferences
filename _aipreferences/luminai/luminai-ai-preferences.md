---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: bypass any measures Company may use to prevent or restrict access to the Services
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
    x-probed: https://luminai.com
  train_ai:
    stance: prohibited
    text: utilize the Services (including without limitation any AI models or derivatives thereof), to train, improve or have trained or improved an AI model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Luminai
provenance_date: '2026-11-10'
provider_name: Luminai
provider_slug: luminai
slug: luminai-ai-preferences
source_date: '2026-11-10'
source_filename: luminai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.luminai.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Luminai\naid: luminai\nurl: https://www.luminai.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: utilize the Services (including without limitation any AI models or derivatives thereof), to train, improve\n    or have trained or improved an AI model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: bypass any measures Company may use to prevent or restrict access to the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://luminai.com\n"
source_yaml_url: https://artifacts.apis.io/luminai/ai-preferences/luminai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Luminai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Health System Operations
- Automation
- Artificial Intelligence
- AI Agents
- Workflow Automation
- Revenue Cycle Management
- Business Process Automation
---
