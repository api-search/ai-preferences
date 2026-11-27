---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: probe, overload, scrape, or interfere with it
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: including processing it with the AI features you use
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://careercorner.ai/llms.txt
    x-probed: https://careercorner.ai
  train_ai:
    stance: prohibited
    text: 'You give us permission to store and process them for one purpose: running the service for you'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CareerCorner
provenance_date: '2026-11-09'
provider_name: CareerCorner
provider_slug: careercorner-ai
slug: careercorner-ai-ai-preferences
source_date: '2026-11-09'
source_filename: careercorner-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://careercorner.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CareerCorner\naid: careercorner-ai\nurl: https://careercorner.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 'You give us permission to store and process them for one purpose: running the service for you'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: including processing it with the AI features you use\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: probe, overload, scrape, or interfere with it\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://careercorner.ai/llms.txt\n  x-probed: https://careercorner.ai\n"
source_yaml_url: https://artifacts.apis.io/careercorner-ai/ai-preferences/careercorner-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from CareerCorner's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Job Search
- Coaching
- Careers
- Platform
- Company
---
