---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Access the Site by automated means, including scraping, crawling, or harvesting data, except as permitted by our robots.txt file;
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
    x-probed: https://watney.com
  train_ai:
    stance: prohibited
    text: Use Site content to develop, train, or improve any machine learning or artificial intelligence model
  train_genai:
    stance: prohibited
    text: Use Site content to develop, train, or improve any machine learning or artificial intelligence model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Watney
provenance_date: '2026-11-10'
provider_name: Watney
provider_slug: watney
slug: watney-ai-preferences
source_date: '2026-11-10'
source_filename: watney-ai-preferences.yml
source_heading: AI Preferences
source_page: https://watney.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Watney\naid: watney\nurl: https://watney.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use Site content to develop, train, or improve any machine learning or artificial intelligence model\ntrain_genai:\n  stance: prohibited\n  text: Use Site content to develop, train, or improve any machine learning or artificial intelligence model\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Access the Site by automated means, including scraping, crawling, or harvesting data, except\
  \ as permitted\n    by our robots.txt file;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://watney.com\n"
source_yaml_url: https://artifacts.apis.io/watney/ai-preferences/watney-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Watney's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Robotics
- Artificial Intelligence
- Automation
- Space
---
