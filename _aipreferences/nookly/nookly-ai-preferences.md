---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Automatically or programmatically extract data or Output (defined below).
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
    llms_txt_url: https://nookly.com/llms.txt
    x-probed: https://nookly.com
  train_ai:
    stance: conditional
    text: If you do not want us to use your Content to train our models, you can opt-out.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Nookly
provenance_date: '2026-11-10'
provider_name: Nookly
provider_slug: nookly
slug: nookly-ai-preferences
source_date: '2026-11-10'
source_filename: nookly-ai-preferences.yml
source_heading: AI Preferences
source_page: https://nookly.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nookly\naid: nookly\nurl: https://nookly.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: If you do not want us to use your Content to train our models, you can opt-out.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Automatically or programmatically extract data or Output (defined below).\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://nookly.com/llms.txt\n  x-probed: https://nookly.com\n"
source_yaml_url: https://artifacts.apis.io/nookly/ai-preferences/nookly-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Nookly's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Children
- Education
- EdTech
- Social Emotional Learning
- Personalization
- Therapy
- Neurodiversity
- Content Platform
---
