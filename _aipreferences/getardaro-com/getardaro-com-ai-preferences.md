---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Customer may not copy, resell, sublicense, reverse engineer, scrape, or use the service to build a competing product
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
    llms_txt_url: https://getardaro.com/llms.txt
    x-probed: https://getardaro.com
  train_ai:
    stance: conditional
    text: Customer grants Ardaro and its service providers a nonexclusive, worldwide, limited license to host, copy, transmit, display, back up, analyze, and otherwise process Customer Content only as reasonably necessary to provide, secure, maintain, and support the service
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: getardaro-com
provenance_date: '2026-11-09'
provider_name: getardaro-com
provider_slug: getardaro-com
slug: getardaro-com-ai-preferences
source_date: '2026-11-09'
source_filename: getardaro-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://getardaro.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: getardaro-com\naid: getardaro-com\nurl: https://getardaro.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Customer grants Ardaro and its service providers a nonexclusive, worldwide, limited license to host, copy,\n    transmit, display, back up, analyze, and otherwise process Customer Content only as reasonably necessary to\n    provide, secure, maintain, and support the service\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Customer\
  \ may not copy, resell, sublicense, reverse engineer, scrape, or use the service to build a competing\n    product\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://getardaro.com/llms.txt\n  x-probed: https://getardaro.com\n"
source_yaml_url: https://artifacts.apis.io/getardaro-com/ai-preferences/getardaro-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from getardaro-com's own page on 2026-11-09.
synthetic: false
tags:
- Construction
- Software
- Contractors
- Field Management
- Voice Notes
---
