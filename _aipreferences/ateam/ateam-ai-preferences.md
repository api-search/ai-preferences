---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: harvest, collect, gather or assemble information or data regarding other users
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: such third parties may include artificial intelligence services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.a.team/llms.txt
    x-probed: https://www.a.team
  train_ai:
    stance: conditional
    text: any such AI service is required to use your Content in accordance with their most protective privacy settings (e.g., it won't use your Content to train models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: A.Team
provenance_date: '2026-11-09'
provider_name: A.Team
provider_slug: ateam
slug: ateam-ai-preferences
source_date: '2026-11-09'
source_filename: ateam-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.a.team/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: A.Team\naid: ateam\nurl: https://www.a.team/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: any such AI service is required to use your Content in accordance with their most protective privacy settings\n    (e.g., it won't use your Content to train models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: such third parties may include artificial intelligence services\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: harvest, collect, gather or assemble information or data regarding\
  \ other users\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.a.team/llms.txt\n  x-probed: https://www.a.team\n"
source_yaml_url: https://artifacts.apis.io/ateam/ai-preferences/ateam-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from A.Team's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Talent Network
- AI Talent
- Staffing
- AI Agents
- Engineering
- Consulting
---
