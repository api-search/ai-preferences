---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by "bots" or other automated methods are not permitted.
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
    llms_txt_url: https://www.timely.com/llms.txt
    x-probed: https://www.timely.com
  train_ai:
    stance: conditional
    text: Following termination of the Service, only aggregated and anonymised data will be kept by Timely for the purpose of machine learning and statistics.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Memory
provenance_date: '2026-11-10'
provider_name: Memory
provider_slug: memory
slug: memory-ai-preferences
source_date: '2026-11-10'
source_filename: memory-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.timely.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Memory\naid: memory\nurl: https://www.timely.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Following termination of the Service, only aggregated and anonymised data will be kept by Timely for the\n    purpose of machine learning and statistics.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by \"bots\" or other automated methods are not permitted.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.timely.com/llms.txt\n  x-probed: https://www.timely.com\n"
source_yaml_url: https://artifacts.apis.io/memory/ai-preferences/memory-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
summary_line: 2 quoted statements, read from Memory's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Time Tracking
- Timesheets
- Productivity
- Project Management
- Professional Services
- Reporting
- Automation
- Artificial Intelligence
- Software-as-a-Service
---
