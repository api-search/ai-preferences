---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (whether through deep-link, page scrape, robots, spiders, automatic devices or manual processes)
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
    x-probed: https://udaan.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: allowed
    text: You grant us non-exclusive, worldwide, perpetual, royalty free and transferable license to use, modify, adapt, enhance, refine, transform, and create derivative works of such User Content, including but not limited to the use of generative AI technologies, tools, or services.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Udaan
provenance_date: '2026-11-10'
provider_name: Udaan
provider_slug: udaan
slug: udaan-ai-preferences
source_date: '2026-11-10'
source_filename: udaan-ai-preferences.yml
source_heading: AI Preferences
source_page: https://udaan.com/s/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Udaan\naid: udaan\nurl: https://udaan.com/s/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: allowed\n  text: You grant us non-exclusive, worldwide, perpetual, royalty free and transferable license to use, modify,\n    adapt, enhance, refine, transform, and create derivative works of such User Content, including but not limited\n    to the use of generative AI technologies, tools, or services.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (whether through\
  \ deep-link, page scrape, robots, spiders, automatic devices or manual processes)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://udaan.com\n"
source_yaml_url: https://artifacts.apis.io/udaan/ai-preferences/udaan-ai-preferences.yml
stated_fields:
- train_genai
- agent_actions
summary_line: 2 quoted statements, read from Udaan's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Marketplace
- B2B
- E-Commerce
- Wholesale
- Retail
- India
- Supply Chain
---
