---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    llms_txt_url: https://www.skello.io/llms.txt
    x-probed: https://www.skello.io
  train_ai:
    stance: conditional
    text: Skello is authorized to irrevocably use anonymized and aggregated data resulting from the Client's use of the Solution, for the purposes of improving its services, developing new services, training statistical or algorithmic models and producing statistics.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Skello
provenance_date: '2026-11-10'
provider_name: Skello
provider_slug: skello
slug: skello-ai-preferences
source_date: '2026-11-10'
source_filename: skello-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.skello.io/en/landing/general-terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Skello\naid: skello\nurl: https://www.skello.io/en/landing/general-terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Skello is authorized to irrevocably use anonymized and aggregated data resulting from the Client's use of\n    the Solution, for the purposes of improving its services, developing new services, training statistical or algorithmic\n    models and producing statistics.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.skello.io/llms.txt\n  x-probed: https://www.skello.io\n"
source_yaml_url: https://artifacts.apis.io/skello/ai-preferences/skello-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Skello's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Applicative Saas
- Workforce Management
- Employee Scheduling
- Time and Attendance
- Human Resources
- Shift Planning
- Payroll
- Scheduling
---
