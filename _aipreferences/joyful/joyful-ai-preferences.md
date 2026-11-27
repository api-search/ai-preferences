---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (v) access the Services via any bot, web crawler or non-human user;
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
    llms_txt_url: null
    x-probed: https://www.joyfulhealth.com
  train_ai:
    stance: conditional
    text: on a de-identified basis, any Subscriber Content or other information which Joyful Health learns, acquires or obtains in connection with this Agreement
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Joyful
provenance_date: '2026-11-09'
provider_name: Joyful
provider_slug: joyful
slug: joyful-ai-preferences
source_date: '2026-11-09'
source_filename: joyful-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.joyfulhealth.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Joyful\naid: joyful\nurl: https://www.joyfulhealth.com/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: on a de-identified basis, any Subscriber Content or other information which Joyful Health learns, acquires\n    or obtains in connection with this Agreement\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (v) access the Services via any bot, web crawler or non-human user;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.joyfulhealth.com\n"
source_yaml_url: https://artifacts.apis.io/joyful/ai-preferences/joyful-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Joyful's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Revenue Cycle Management
- Medical Billing
- Claims
- Denial Management
- Artificial Intelligence
- Healthcare Finance
---
