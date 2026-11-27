---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape StackYard in a way that burdens the service, or bypass access controls.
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
    content_signals: true
    llms_txt_url: null
    x-probed: https://stackyard.ai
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
name: StackYard
provenance_date: '2026-11-10'
provider_name: StackYard
provider_slug: stackyard
slug: stackyard-ai-preferences
source_date: '2026-11-10'
source_filename: stackyard-ai-preferences.yml
source_heading: AI Preferences
source_page: https://stackyard.ai/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: StackYard\naid: stackyard\nurl: https://stackyard.ai/legal\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape StackYard in a way that burdens the service, or bypass access controls.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://stackyard.ai\n"
source_yaml_url: https://artifacts.apis.io/stackyard/ai-preferences/stackyard-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from StackYard's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Marketplace
- Directory
- Reviews
- AI Tools
---
