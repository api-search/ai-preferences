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
    llms_txt_url: null
    x-probed: https://www.trycents.com
  train_ai:
    stance: conditional
    text: certain of our Subprocessors (as defined below) may use Assist Data for model training if Customer does not affirmatively opt out.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cents
provenance_date: '2026-11-09'
provider_name: Cents
provider_slug: cents
slug: cents-ai-preferences
source_date: '2026-11-09'
source_filename: cents-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.trycents.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cents\naid: cents\nurl: https://www.trycents.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: certain of our Subprocessors (as defined below) may use Assist Data for model training if Customer does\n    not affirmatively opt out.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://www.trycents.com\n"
source_yaml_url: https://artifacts.apis.io/cents/ai-preferences/cents-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Cents's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Vertical Software
- Laundry
- Point-of-Sale
- Payments
- Business Management
- Pickup and Delivery
- Software-as-a-Service
- Small Business
---
