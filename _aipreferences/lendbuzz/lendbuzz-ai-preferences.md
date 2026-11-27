---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use bots or automated tools without authorization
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
    x-probed: https://www.lendbuzz.com
  train_ai:
    stance: prohibited
    text: Access or use the Site to reverse engineer, decompile, disassemble, copy, scrape, crawl, index, data mine, train or test artificial intelligence models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Lendbuzz
provenance_date: '2026-11-09'
provider_name: Lendbuzz
provider_slug: lendbuzz
slug: lendbuzz-ai-preferences
source_date: '2026-11-09'
source_filename: lendbuzz-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.lendbuzz.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Lendbuzz\naid: lendbuzz\nurl: https://www.lendbuzz.com/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Access or use the Site to reverse engineer, decompile, disassemble, copy, scrape, crawl, index, data mine,\n    train or test artificial intelligence models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use bots or automated tools without authorization\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.lendbuzz.com\n"
source_yaml_url: https://artifacts.apis.io/lendbuzz/ai-preferences/lendbuzz-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Lendbuzz's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Auto Lending
- Automotive
- Financial Services
- Fintech
- Lending
- Credit
- Machine Learning
- Consumer Finance
- Dealers
---
