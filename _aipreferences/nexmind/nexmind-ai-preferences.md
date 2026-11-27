---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Employ any robot, spider, scraper, data mining tool, data gathering or extraction tool, or any other automated method to access, collect, copy, or record the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: AI Services rely on machine learning models that generate predictions based on patterns in data.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.nexlaw.ai/llms.txt
    x-probed: https://nexlaw.ai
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
name: NexMind
provenance_date: '2026-11-10'
provider_name: NexMind
provider_slug: nexmind
slug: nexmind-ai-preferences
source_date: '2026-11-10'
source_filename: nexmind-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nexlaw.ai/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: NexMind\naid: nexmind\nurl: https://www.nexlaw.ai/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: AI Services rely on machine learning models that generate predictions based on patterns in data.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Employ any robot, spider, scraper, data mining tool, data gathering or extraction tool, or any other automated\n    method to access, collect, copy, or record the Services\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.nexlaw.ai/llms.txt\n  x-probed: https://nexlaw.ai\n"
source_yaml_url: https://artifacts.apis.io/nexmind/ai-preferences/nexmind-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from NexMind's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Legal
- Legal AI
- Legal Research
- Artificial Intelligence
- Litigation
- Document Analysis
- Software-as-a-Service
---
