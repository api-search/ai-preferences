---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use data mining, scraping, robots, or similar extraction methods.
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
    x-probed: https://exowatt.com
  train_ai:
    stance: prohibited
    text: Use the Services to train artificial intelligence or machine learning tools.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Exowatt
provenance_date: '2026-11-09'
provider_name: Exowatt
provider_slug: exowatt
slug: exowatt-ai-preferences
source_date: '2026-11-09'
source_filename: exowatt-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.exowatt.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Exowatt\naid: exowatt\nurl: https://www.exowatt.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the Services to train artificial intelligence or machine learning tools.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use data mining, scraping, robots, or similar extraction methods.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://exowatt.com\n"
source_yaml_url: https://artifacts.apis.io/exowatt/ai-preferences/exowatt-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Exowatt's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Energy
- Clean Energy
- Solar
- Energy Storage
- Data Center
- Climate Tech
- Hardware
---
