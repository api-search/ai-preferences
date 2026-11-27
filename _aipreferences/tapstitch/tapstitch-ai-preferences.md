---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you shall not use any manual or automated software, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services provide Merchants with tools to create, upload, and manage their Designs, including features that leverage generative artificial intelligence technologies
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.tapstitch.com/llms.txt
    x-probed: https://www.tapstitch.com
  train_ai:
    stance: allowed
    text: to train, develop, enhance, and improve the Services and any underlying algorithms, models, and related technology, including in de-identified or aggregated form.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Tapstitch
provenance_date: '2026-11-10'
provider_name: Tapstitch
provider_slug: tapstitch
slug: tapstitch-ai-preferences
source_date: '2026-11-10'
source_filename: tapstitch-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.tapstitch.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tapstitch\naid: tapstitch\nurl: https://www.tapstitch.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: to train, develop, enhance, and improve the Services and any underlying algorithms, models, and related\n    technology, including in de-identified or aggregated form.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services provide Merchants with tools to create, upload, and manage their Designs, including features\n    that leverage generative artificial intelligence technologies\nagent_onboarding:\n  stance: unstated\n  text:\
  \ null\nagent_actions:\n  stance: prohibited\n  text: you shall not use any manual or automated software, devices or other processes (including but not limited\n    to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.tapstitch.com/llms.txt\n  x-probed: https://www.tapstitch.com\n"
source_yaml_url: https://artifacts.apis.io/tapstitch/ai-preferences/tapstitch-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Tapstitch's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Commerce
- Print on Demand
- Apparel
- Dropshipping
- E-Commerce
- Fashion
- Fulfillment
---
