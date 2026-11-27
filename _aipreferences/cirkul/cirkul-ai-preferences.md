---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'You may not: (i) use any automated or programmatic method to extract data or AI Outputs or to circumvent limits on AI Outputs, including scraping, web harvesting, or web data extraction'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You may, accordingly, interact with AI-powered technology made available by Cirkul
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://drinkcirkul.com/llms.txt
    x-probed: https://drinkcirkul.com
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
name: Cirkul
provenance_date: '2026-11-09'
provider_name: Cirkul
provider_slug: cirkul
slug: cirkul-ai-preferences
source_date: '2026-11-09'
source_filename: cirkul-ai-preferences.yml
source_heading: AI Preferences
source_page: https://drinkcirkul.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cirkul\naid: cirkul\nurl: https://drinkcirkul.com/policies/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You may, accordingly, interact with AI-powered technology made available by Cirkul\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'You may not: (i) use any automated or programmatic method to extract data or AI Outputs or to circumvent\n    limits on AI Outputs, including scraping, web harvesting, or web data\
  \ extraction'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://drinkcirkul.com/llms.txt\n  x-probed: https://drinkcirkul.com\n"
source_yaml_url: https://artifacts.apis.io/cirkul/ai-preferences/cirkul-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Cirkul's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Beverages
- Consumer Packaged Goods
- Direct to Consumer
- E-Commerce
- Retail
- Subscription Commerce
- Agentic Commerce
- MCP
- Universal Commerce Protocol
- Shopify
- Hydration
---
