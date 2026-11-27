---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you shall not use any manual or automated software, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to “scrape” or download data from any web pages contained in the Website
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
    llms_txt_url: https://runway.com/llms.txt
    x-probed: https://runway.com
  train_ai:
    stance: allowed
    text: Inputs and Outputs may be used by the Company to train and improve its AI models, algorithms and related technology, products and services
  train_genai:
    stance: allowed
    text: Inputs and Outputs may be used by the Company to train and improve its AI models, algorithms and related technology, products and services
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Runway Financial
provenance_date: '2026-11-10'
provider_name: Runway Financial
provider_slug: runway-com
slug: runway-com-ai-preferences
source_date: '2026-11-10'
source_filename: runway-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://runway.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Runway Financial\naid: runway-com\nurl: https://runway.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: Inputs and Outputs may be used by the Company to train and improve its AI models, algorithms and related\n    technology, products and services\ntrain_genai:\n  stance: allowed\n  text: Inputs and Outputs may be used by the Company to train and improve its AI models, algorithms and related\n    technology, products and services\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: you shall not use any manual or automated software, devices or other processes (including but not limited\n    to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to “scrape” or download data\n    from any web pages contained in the Website\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://runway.com/llms.txt\n  x-probed: https://runway.com\n"
source_yaml_url: https://artifacts.apis.io/runway-com/ai-preferences/runway-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Runway Financial's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Banking
- Payments
---
