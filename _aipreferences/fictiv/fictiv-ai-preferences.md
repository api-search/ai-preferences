---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any data mining, robots or similar data gathering or extraction methods designed to scrape or extract data from our Services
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
    llms_txt_url: https://www.fictiv.com/llms.txt
    x-probed: https://www.fictiv.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: conditional
    text: Fictiv shall not use Customer data to train, fine-tune, or otherwise improve any generative artificial intelligence models or systems (including large language models or similar technologies), except to the extent such Customer data has been irreversibly de-identified and aggregated
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Fictiv
provenance_date: '2026-11-09'
provider_name: Fictiv
provider_slug: fictiv
slug: fictiv-ai-preferences
source_date: '2026-11-09'
source_filename: fictiv-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.fictiv.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fictiv\naid: fictiv\nurl: https://www.fictiv.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: conditional\n  text: Fictiv shall not use Customer data to train, fine-tune, or otherwise improve any generative artificial intelligence\n    models or systems (including large language models or similar technologies), except to the extent such Customer\n    data has been irreversibly de-identified and aggregated\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: use any data mining, robots or similar data gathering or extraction methods designed to scrape or extract\n    data from our Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.fictiv.com/llms.txt\n  x-probed: https://www.fictiv.com\n"
source_yaml_url: https://artifacts.apis.io/fictiv/ai-preferences/fictiv-ai-preferences.yml
stated_fields:
- train_genai
- agent_actions
summary_line: 2 quoted statements, read from Fictiv's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Hardware
- Manufacturing
- Digital Manufacturing
- Supply Chain
- CNC Machining
- 3D Printing
- Injection Molding
- Sourcing
- Prototyping
---
