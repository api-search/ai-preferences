---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scrape, data mine, or use automated tools to access our Services without permission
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
    x-probed: https://videogame.ai
  train_ai:
    stance: allowed
    text: we retain the right to use anonymized and aggregated data derived from your use of our Services to improve our AI models and Services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: videogame.ai
provenance_date: '2026-11-10'
provider_name: videogame.ai
provider_slug: videogameai
slug: videogameai-ai-preferences
source_date: '2026-11-10'
source_filename: videogameai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.videogame.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: videogame.ai\naid: videogameai\nurl: https://www.videogame.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: we retain the right to use anonymized and aggregated data derived from your use of our Services to improve\n    our AI models and Services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scrape, data mine, or use automated tools to access our Services without permission\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://videogame.ai\n"
source_yaml_url: https://artifacts.apis.io/videogameai/ai-preferences/videogameai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from videogame.ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Gaming
- Video Games
- Game Development
- Artificial Intelligence
- AI Agents
- LiveOps
- Multiplayer
---
