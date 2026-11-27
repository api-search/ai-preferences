---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Monitor, gather, copy, or distribute the Content (except as may be a result of standard search engine activity or use of a standard browser) on the Service by using any robot, rover, "bot", spider, scraper, crawler, spyware, engine, device, software, extraction tool, or any other automatic device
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.vegahealth.com
  train_ai:
    stance: prohibited
    text: Use the Service or Content to train, fine-tune, or validate any machine learning or any other artificial intelligence algorithm.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Vega Health
provenance_date: '2026-11-10'
provider_name: Vega Health
provider_slug: vega-health
slug: vega-health-ai-preferences
source_date: '2026-11-10'
source_filename: vega-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.vegahealth.com/policies/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vega Health\naid: vega-health\nurl: https://www.vegahealth.com/policies/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the Service or Content to train, fine-tune, or validate any machine learning or any other artificial\n    intelligence algorithm.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Monitor, gather, copy, or distribute the Content (except as may be a result of standard search engine activity\n    or use of a standard\
  \ browser) on the Service by using any robot, rover, \"bot\", spider, scraper, crawler, spyware,\n    engine, device, software, extraction tool, or any other automatic device\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.vegahealth.com\n"
source_yaml_url: https://artifacts.apis.io/vega-health/ai-preferences/vega-health-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Vega Health's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Artificial Intelligence
- Clinical AI
- AI Governance
- Marketplace
- Health Systems
---
