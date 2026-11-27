---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not use any other manual or automated means, (including “data scraping,” crawlers or bots) in order to access or obtain the Service.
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
    x-probed: https://www.rb2b.com
  train_ai:
    stance: allowed
    text: analyze Submitted Data, including through the use of techniques such as machine learning, in order to provide, develop and improve the Service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: RB2B
provenance_date: '2026-11-10'
provider_name: RB2B
provider_slug: rb2b
slug: rb2b-ai-preferences
source_date: '2026-11-10'
source_filename: rb2b-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rb2b.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RB2B\naid: rb2b\nurl: https://www.rb2b.com/terms-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: analyze Submitted Data, including through the use of techniques such as machine learning, in order to provide,\n    develop and improve the Service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You shall not use any other manual or automated means, (including “data scraping,” crawlers or bots) in\n    order to access or obtain the Service.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.rb2b.com\n"
source_yaml_url: https://artifacts.apis.io/rb2b/ai-preferences/rb2b-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from RB2B's own page on 2026-11-10.
synthetic: false
tags:
- Identity Resolution
- Visitor Identification
- B2B Data
- Lead Generation
- Sales Intelligence
- Marketing
- Data Enrichment
- LinkedIn Enrichment
- Hashed Email
- Mobile Ad ID
- Firmographics
- Webhook
- Pixel
- AdTech
- Identity Graph
- MCP
---
