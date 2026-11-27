---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not use or attempt to use any “scraper,” “robot,” “bot,” “spider,” “data mining,” “computer code,” or any other automate device, program, tool, algorithm, process or methodology to access, acquire, copy, or monitor any portion of the Service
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
    x-probed: https://bloomberg.com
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
name: Bloomberg Valuation Service (BVAL)
provenance_date: '2026-11-09'
provider_name: Bloomberg Valuation Service (BVAL)
provider_slug: bloomberg-valuation-service-bval
slug: bloomberg-valuation-service-bval-ai-preferences
source_date: '2026-11-09'
source_filename: bloomberg-valuation-service-bval-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bloomberg.com/notices/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bloomberg Valuation Service (BVAL)\naid: bloomberg-valuation-service-bval\nurl: https://www.bloomberg.com/notices/tos/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You shall not use or attempt to use any “scraper,” “robot,” “bot,” “spider,” “data mining,” “computer code,”\n    or any other automate device, program, tool, algorithm, process or methodology to access, acquire,\
  \ copy, or\n    monitor any portion of the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://bloomberg.com\n"
source_yaml_url: https://artifacts.apis.io/bloomberg-valuation-service-bval/ai-preferences/bloomberg-valuation-service-bval-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Bloomberg Valuation Service (BVAL)'s own page on 2026-11-09.
synthetic: false
tags:
- BVAL
- Evaluated Pricing
- Fixed Income
- Fair Value
- Bond Pricing
- Municipal Bonds
- Structured Products
- Bloomberg
---
