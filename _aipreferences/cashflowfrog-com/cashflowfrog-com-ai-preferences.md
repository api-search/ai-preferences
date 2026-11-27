---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, other automated device or any tool-bar, web-bar, other web-client, device, software, routine or manual process, to access the Service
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
    llms_txt_url: https://cashflowfrog.com/llms.txt
    x-probed: https://cashflowfrog.com
  train_ai:
    stance: conditional
    text: We may generate and use data that is aggregated, de-identified, or anonymized such that it does not identify you or any individual, for purposes of operating, analyzing, and improving the Service, including the development of forecasting models and features.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cash Flow Frog
provenance_date: '2026-11-09'
provider_name: Cash Flow Frog
provider_slug: cashflowfrog-com
slug: cashflowfrog-com-ai-preferences
source_date: '2026-11-09'
source_filename: cashflowfrog-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cashflowfrog.com/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cash Flow Frog\naid: cashflowfrog-com\nurl: https://cashflowfrog.com/terms-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We may generate and use data that is aggregated, de-identified, or anonymized such that it does not identify\n    you or any individual, for purposes of operating, analyzing, and improving the Service, including the development\n    of forecasting models and features.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text:\
  \ Use any robot, spider, other automated device or any tool-bar, web-bar, other web-client, device, software,\n    routine or manual process, to access the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cashflowfrog.com/llms.txt\n  x-probed: https://cashflowfrog.com\n"
source_yaml_url: https://artifacts.apis.io/cashflowfrog-com/ai-preferences/cashflowfrog-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Cash Flow Frog's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- Forecasting
- Software-as-a-Service
- Accounting
- Small Business
---
