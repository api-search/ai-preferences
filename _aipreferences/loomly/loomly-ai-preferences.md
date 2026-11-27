---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any data mining or similar automated or manual data extraction, gathering or scraping methods in connection with the Service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: the Service automatically analyzes your existing website and/or social media content to assess tone, style, and communication patterns
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.loomly.com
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
name: Loomly
provenance_date: '2026-11-09'
provider_name: Loomly
provider_slug: loomly
slug: loomly-ai-preferences
source_date: '2026-11-09'
source_filename: loomly-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.loomly.com/terms/en
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Loomly\naid: loomly\nurl: https://www.loomly.com/terms/en\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: the Service automatically analyzes your existing website and/or social media content to assess tone, style,\n    and communication patterns\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any data mining or similar automated or manual data extraction, gathering or scraping methods in connection\n    with the Service\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.loomly.com\n"
source_yaml_url: https://artifacts.apis.io/loomly/ai-preferences/loomly-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Loomly's own page on 2026-11-09.
synthetic: false
tags:
- Social Media
- Content Calendar
- Scheduling
- Approval Workflows
- Analytics
- Brand Management
- Publishing
- Community Management
- Marketing
- Social Media Management
---
