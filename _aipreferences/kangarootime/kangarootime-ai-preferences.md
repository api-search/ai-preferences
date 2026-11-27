---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (g) engage in any automated use of the system, such as using scripts to send comments or messages, or using any data mining, robots, or similar data gathering and extraction tools
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses
  agent_purchases:
    stance: prohibited
    text: (d) use a buying agent or purchasing agent to make purchases on the website
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://kangarootime.com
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
name: Kangarootime
provenance_date: '2026-11-09'
provider_name: Kangarootime
provider_slug: kangarootime
slug: kangarootime-ai-preferences
source_date: '2026-11-09'
source_filename: kangarootime-ai-preferences.yml
source_heading: AI Preferences
source_page: https://kangarootime.com/kangarootime-end-user-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kangarootime\naid: kangarootime\nurl: https://kangarootime.com/kangarootime-end-user-agreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n  text: (g) engage in any automated use of the system, such as using scripts to send comments or messages, or using\n    any data mining, robots, or similar data gathering and extraction tools\nagent_purchases:\n\
  \  stance: prohibited\n  text: (d) use a buying agent or purchasing agent to make purchases on the website\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://kangarootime.com\n"
source_yaml_url: https://artifacts.apis.io/kangarootime/ai-preferences/kangarootime-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Kangarootime's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Childcare
- Early Childhood Education
- Education
- Child Care Management
- Enrollment
- Billing
- Payments
- Attendance
- Parent Communication
- Staff Management
- Business Intelligence
- Data Feed
- Software-as-a-Service
---
