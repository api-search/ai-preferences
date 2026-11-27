---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to use any robot, spider, or other automatic device, process (whether automatic or manual), or means to access the Site for any purpose
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Qwick may use automated systems, including artificial intelligence and machine-learning models
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.qwick.com
  train_ai:
    stance: conditional
    text: improve the quality, accuracy, fairness, and safety of Qwick's matching, scoring, and AI Systems
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Qwick
provenance_date: '2026-11-10'
provider_name: Qwick
provider_slug: qwick
slug: qwick-ai-preferences
source_date: '2026-11-10'
source_filename: qwick-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.qwick.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Qwick\naid: qwick\nurl: https://www.qwick.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: improve the quality, accuracy, fairness, and safety of Qwick's matching, scoring, and AI Systems\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Qwick may use automated systems, including artificial intelligence and machine-learning models\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: to use any robot, spider, or other automatic device, process (whether automatic or manual),\
  \ or means to\n    access the Site for any purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.qwick.com\n"
source_yaml_url: https://artifacts.apis.io/qwick/ai-preferences/qwick-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Qwick's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Marketplace
- Hospitality
- Staffing
- Workforce Management
- Gig Economy
- Payroll
- Scheduling
- On-Demand Labor
---
