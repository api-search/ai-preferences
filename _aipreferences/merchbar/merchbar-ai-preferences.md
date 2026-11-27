---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Bypass any robot exclusion headers or other measures we employ to restrict access to the service or use any software, technology, or device to send content or messages, scrape, spider, or crawl the Service, or harvest or manipulate data.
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
    content_signals: true
    llms_txt_url: null
    x-probed: https://www.merchbar.com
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
name: Merchbar
provenance_date: '2026-11-10'
provider_name: Merchbar
provider_slug: merchbar
slug: merchbar-ai-preferences
source_date: '2026-11-10'
source_filename: merchbar-ai-preferences.yml
source_heading: AI Preferences
source_page: https://help.merchbar.com/hc/en-us/articles/360044115794-Terms-of-Service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Merchbar\naid: merchbar\nurl: https://help.merchbar.com/hc/en-us/articles/360044115794-Terms-of-Service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Bypass any robot exclusion headers or other measures we employ to restrict access to the service or use\n    any software, technology, or device to send content or messages, scrape, spider, or crawl the Service, or harvest\n  \
  \  or manipulate data.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.merchbar.com\n"
source_yaml_url: https://artifacts.apis.io/merchbar/ai-preferences/merchbar-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Merchbar's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Music
- Merchandise
- E-Commerce
- Retail
- Vinyl
- Consumer
---
