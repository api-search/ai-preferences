---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, crawl or harvest the Service, or access it by any means other than the documented API with a valid Key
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
    x-probed: https://eskape.pro
  train_ai:
    stance: prohibited
    text: use the Output or the Service to build, train, calibrate or improve a pricing, odds or prediction service or model, whether for yourself or for others
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ESKape Sportsbook Feed
provenance_date: '2026-11-09'
provider_name: ESKape Sportsbook Feed
provider_slug: eskape
slug: eskape-ai-preferences
source_date: '2026-11-09'
source_filename: eskape-ai-preferences.yml
source_heading: AI Preferences
source_page: https://eskape.pro/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ESKape Sportsbook Feed\naid: eskape\nurl: https://eskape.pro/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Output or the Service to build, train, calibrate or improve a pricing, odds or prediction service\n    or model, whether for yourself or for others\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, crawl or harvest the Service, or access it by any means other than the documented API with a valid\n    Key\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://eskape.pro\n"
source_yaml_url: https://artifacts.apis.io/eskape/ai-preferences/eskape-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from ESKape Sportsbook Feed's own page on 2026-11-09.
synthetic: false
tags:
- Sportsbook
- Odds API
- B2B
- Football
- Betting
---
