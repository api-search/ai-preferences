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
    content_signals: true
    llms_txt_url: https://avrea.com/llms.txt
    x-probed: https://avrea.com
  train_ai:
    stance: conditional
    text: the Supplier's use of Customer Data for the purposes set out in this sub-clause (c) shall be limited to anonymised data only
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Avrea
provenance_date: '2026-11-09'
provider_name: Avrea
provider_slug: avrea
slug: avrea-ai-preferences
source_date: '2026-11-09'
source_filename: avrea-ai-preferences.yml
source_heading: AI Preferences
source_page: https://avrea.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Avrea\naid: avrea\nurl: https://avrea.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: the Supplier's use of Customer Data for the purposes set out in this sub-clause (c) shall be limited to\n    anonymised data only\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://avrea.com/llms.txt\n\
  \  x-probed: https://avrea.com\n"
source_yaml_url: https://artifacts.apis.io/avrea/ai-preferences/avrea-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Avrea's own page on 2026-11-09.
synthetic: false
tags:
- Company
- CI/CD
- Continuous Integration
- GitHub Actions
- Build Infrastructure
- Runners
- Caching
- Observability
- DevOps
- Developer Tools
---
