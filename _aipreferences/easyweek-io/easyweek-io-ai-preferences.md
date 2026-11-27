---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Actions performed through a connected assistant count as actions of the Customer, and EasyWeek applies to them the same rules, validation, and end-customer notifications as to the same actions performed in the dashboard.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: EasyWeek may process Customer Data through AI sub-processors as listed in the Sub-processors page.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://easyweek.io/llms.txt
    x-probed: https://easyweek.io
  train_ai:
    stance: conditional
    text: AI providers operate under contractual obligations that prevent retention of Customer Data beyond the API request and prevent its use to train foundation models, except where the Customer has opted in to a specific feature that says otherwise.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: easyweek-io
provenance_date: '2026-11-09'
provider_name: easyweek-io
provider_slug: easyweek-io
slug: easyweek-io-ai-preferences
source_date: '2026-11-09'
source_filename: easyweek-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://easyweek.io/business/terms-and-policies
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: easyweek-io\naid: easyweek-io\nurl: https://easyweek.io/business/terms-and-policies\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: AI providers operate under contractual obligations that prevent retention of Customer Data beyond the API\n    request and prevent its use to train foundation models, except where the Customer has opted in to a specific\n    feature that says otherwise.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: EasyWeek may process Customer Data through AI sub-processors as listed in the Sub-processors page.\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Actions performed through a connected assistant count as actions of the Customer, and EasyWeek applies to\n    them the same rules, validation, and end-customer notifications as to the same actions performed in the dashboard.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://easyweek.io/llms.txt\n  x-probed: https://easyweek.io\n"
source_yaml_url: https://artifacts.apis.io/easyweek-io/ai-preferences/easyweek-io-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from easyweek-io's own page on 2026-11-09.
synthetic: false
tags:
- Marketplace
- Booking
- Services
- US
- Consumer
---
