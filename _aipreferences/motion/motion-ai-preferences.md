---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: THE SERVICES MAY NOT BE ACCESSED FOR PURPOSES OF MONITORING THEIR AVAILABILITY, PERFORMANCE OR FUNCTIONALITY, OR FOR ANY OTHER BENCHMARKING OR COMPETITIVE PURPOSES.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Customer Data submitted by Customer or its Permitted Users, including Prompts, is sent to the Third-Party AI Services for processing.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://motionapp.com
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
name: Motion
provenance_date: '2026-11-10'
provider_name: Motion
provider_slug: motion
slug: motion-ai-preferences
source_date: '2026-11-10'
source_filename: motion-ai-preferences.yml
source_heading: AI Preferences
source_page: https://motionapp.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Motion\naid: motion\nurl: https://motionapp.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Customer Data submitted by Customer or its Permitted Users, including Prompts, is sent to the Third-Party\n    AI Services for processing.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: THE SERVICES MAY NOT BE ACCESSED FOR PURPOSES OF MONITORING THEIR AVAILABILITY, PERFORMANCE OR FUNCTIONALITY,\n    OR FOR ANY OTHER BENCHMARKING\
  \ OR COMPETITIVE PURPOSES.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://motionapp.com\n"
source_yaml_url: https://artifacts.apis.io/motion/ai-preferences/motion-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Motion's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Creative Analytics
- Advertising
- Marketing Analytics
- Performance Marketing
- Ad Reporting
- Creative Strategy
- Software-as-a-Service
- MCP
- Agent Surface
---
