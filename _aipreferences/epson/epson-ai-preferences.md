---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not scrape the Site, or use any deep-links, robots, spiders, or any other automated program or process, or equivalent manual process, to access, copy, harvest, scan, or monitor the Site and its contents.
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
    x-probed: https://epson.com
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
name: Epson
provenance_date: '2026-11-09'
provider_name: Epson
provider_slug: epson
slug: epson-ai-preferences
source_date: '2026-11-09'
source_filename: epson-ai-preferences.yml
source_heading: AI Preferences
source_page: https://epson.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Epson\naid: epson\nurl: https://epson.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not scrape the Site, or use any deep-links, robots, spiders, or any other automated program or process,\n    or equivalent manual process, to access, copy, harvest, scan, or monitor the Site and its contents.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://epson.com\n"
source_yaml_url: https://artifacts.apis.io/epson/ai-preferences/epson-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Epson's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Printing
- Imaging
- Automation
- Hardware
- Consumer
---
