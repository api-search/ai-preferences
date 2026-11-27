---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, harvest, or systematically extract data from the Service except through functionality Regie provides for that purpose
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
    llms_txt_url: https://regie.ai/llms.txt
    x-probed: https://www.regie.ai
  train_ai:
    stance: prohibited
    text: use the Service to build or train a competing product or dataset
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Regie.ai
provenance_date: '2026-11-10'
provider_name: Regie.ai
provider_slug: regieai
slug: regieai-ai-preferences
source_date: '2026-11-10'
source_filename: regieai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://regie.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Regie.ai\naid: regieai\nurl: https://regie.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Service to build or train a competing product or dataset\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, harvest, or systematically extract data from the Service except through functionality Regie provides\n    for that purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://regie.ai/llms.txt\n  x-probed: https://www.regie.ai\n"
source_yaml_url: https://artifacts.apis.io/regieai/ai-preferences/regieai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Regie.ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Ai Apps
- Sales Engagement
- Sales AI
- Outbound
- Prospecting
- Revenue Operations
- AI Agents
---
