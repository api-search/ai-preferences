---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape or systematically harvest content, abuse the AI assistants with automated traffic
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
    llms_txt_url: https://www.aloha.fyi/llms.txt
    x-probed: https://aloha.fyi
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
name: ALOHA.FYI
provenance_date: '2026-11-09'
provider_name: ALOHA.FYI
provider_slug: aloha-fyi
slug: aloha-fyi-ai-preferences
source_date: '2026-11-09'
source_filename: aloha-fyi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.aloha.fyi/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ALOHA.FYI\naid: aloha-fyi\nurl: https://www.aloha.fyi/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape or systematically harvest content, abuse the AI assistants with automated traffic\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.aloha.fyi/llms.txt\n  x-probed: https://aloha.fyi\n"
source_yaml_url: https://artifacts.apis.io/aloha-fyi/ai-preferences/aloha-fyi-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ALOHA.FYI's own page on 2026-11-09.
synthetic: false
tags:
- Tours
- Activities
- AI Concierge
---
