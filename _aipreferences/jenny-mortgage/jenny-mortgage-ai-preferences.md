---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: an AI assistant, such as ChatGPT or Claude, can call at your request.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: It may restate or summarize a result in its own words, and Jenny Tate does not control what it adds, leaves out or changes.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://jenny.mortgage/llms.txt
    x-probed: https://jenny.mortgage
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
name: Mortgage Tools by Jenny
provenance_date: '2026-11-09'
provider_name: Mortgage Tools by Jenny
provider_slug: jenny-mortgage
slug: jenny-mortgage-ai-preferences
source_date: '2026-11-09'
source_filename: jenny-mortgage-ai-preferences.yml
source_heading: AI Preferences
source_page: https://jenny.mortgage/terms-of-service.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mortgage Tools by Jenny\naid: jenny-mortgage\nurl: https://jenny.mortgage/terms-of-service.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: It may restate or summarize a result in its own words, and Jenny Tate does not control what it adds, leaves\n    out or changes.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: an AI assistant, such as ChatGPT or Claude, can call at your request.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://jenny.mortgage/llms.txt\n  x-probed: https://jenny.mortgage\n"
source_yaml_url: https://artifacts.apis.io/jenny-mortgage/ai-preferences/jenny-mortgage-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Mortgage Tools by Jenny's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Mortgage
- Calculator
- Artificial Intelligence
- Canada
---
