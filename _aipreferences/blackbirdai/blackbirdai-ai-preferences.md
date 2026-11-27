---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access, search, collect information from, or otherwise interact with the Website whether by manual methods or by use of any software, device, script or robot
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: BY ACCESSING OR USING THE AI FEATURES, CUSTOMER HEREBY ACKNOWLEDGES THAT IT HAS READ AND UNDERSTOOD THESE AI TERMS AND AGREES TO BE BOUND BY THEM
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://blackbird.ai
  train_ai:
    stance: allowed
    text: including without limitation in connection with modifying, improving, and enhancing artificial intelligence models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Blackbird.AI
provenance_date: '2026-11-09'
provider_name: Blackbird.AI
provider_slug: blackbirdai
slug: blackbirdai-ai-preferences
source_date: '2026-11-09'
source_filename: blackbirdai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://blackbird.ai/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Blackbird.AI\naid: blackbirdai\nurl: https://blackbird.ai/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: including without limitation in connection with modifying, improving, and enhancing artificial intelligence\n    models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: BY ACCESSING OR USING THE AI FEATURES, CUSTOMER HEREBY ACKNOWLEDGES THAT IT HAS READ AND UNDERSTOOD THESE\n    AI TERMS AND AGREES TO BE BOUND BY THEM\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text:\
  \ Access, search, collect information from, or otherwise interact with the Website whether by manual methods\n    or by use of any software, device, script or robot\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://blackbird.ai\n"
source_yaml_url: https://artifacts.apis.io/blackbirdai/ai-preferences/blackbirdai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Blackbird.AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Risk Intelligence
- Data Analytics
- Enterprise
---
