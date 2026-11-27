---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: engage in or use any data mining, robots, scraping or similar data gathering or extraction methods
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
    x-probed: https://www.discmedicine.com
  train_ai:
    stance: prohibited
    text: engage in or use any data mining, robots, scraping or similar data gathering or extraction methods to create, train, test, or otherwise improve any machine learning algorithms or artificial intelligence system
  train_genai:
    stance: prohibited
    text: including any architectures, models, or weights
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Disc Medicine
provenance_date: '2026-11-09'
provider_name: Disc Medicine
provider_slug: disc-medicine
slug: disc-medicine-ai-preferences
source_date: '2026-11-09'
source_filename: disc-medicine-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.discmedicine.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Disc Medicine\naid: disc-medicine\nurl: https://www.discmedicine.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: engage in or use any data mining, robots, scraping or similar data gathering or extraction methods to create,\n    train, test, or otherwise improve any machine learning algorithms or artificial intelligence system\ntrain_genai:\n  stance: prohibited\n  text: including any architectures, models, or weights\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: engage in or\
  \ use any data mining, robots, scraping or similar data gathering or extraction methods\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.discmedicine.com\n"
source_yaml_url: https://artifacts.apis.io/disc-medicine/ai-preferences/disc-medicine-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Disc Medicine's own page on 2026-11-09.
synthetic: false
tags:
- Biotechnology
- Hematology
- Clinical Trials
- Investor Relations
- Healthcare
---
