---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not use or attempt to use any “scraper,” “robot,” “bot,” “spider,” “data mining,”
  agent_onboarding:
    stance: conditional
    text: If we disable your account, you agree that you will not create another one without our permission.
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
    x-probed: https://bloomberg.com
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
name: Bloomberg Indices
provenance_date: '2026-11-09'
provider_name: Bloomberg Indices
provider_slug: bloomberg-indices
slug: bloomberg-indices-ai-preferences
source_date: '2026-11-09'
source_filename: bloomberg-indices-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bloomberg.com/notices/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bloomberg Indices\naid: bloomberg-indices\nurl: https://www.bloomberg.com/notices/tos/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: If we disable your account, you agree that you will not create another one without our permission.\nagent_actions:\n  stance: prohibited\n  text: You shall not use or attempt to use any “scraper,” “robot,” “bot,” “spider,” “data mining,”\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://bloomberg.com\n"
source_yaml_url: https://artifacts.apis.io/bloomberg-indices/ai-preferences/bloomberg-indices-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Bloomberg Indices's own page on 2026-11-09.
synthetic: false
tags:
- Indices
- Fixed Income
- Equity
- Commodities
- Benchmarks
- Global Aggregate
- Bloomberg
---
