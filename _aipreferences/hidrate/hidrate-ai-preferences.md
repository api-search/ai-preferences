---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Service, or to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Service
  agent_onboarding:
    stance: prohibited
    text: You agree not to create an Account using a false identity or information, or on behalf of someone other than yourself.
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
    llms_txt_url: https://hidratespark.com/llms.txt
    x-probed: https://hidratespark.com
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
name: Hidrate
provenance_date: '2026-11-09'
provider_name: Hidrate
provider_slug: hidrate
slug: hidrate-ai-preferences
source_date: '2026-11-09'
source_filename: hidrate-ai-preferences.yml
source_heading: AI Preferences
source_page: https://hidratespark.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hidrate\naid: hidrate\nurl: https://hidratespark.com/policies/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You agree not to create an Account using a false identity or information, or on behalf of someone other\n    than yourself.\nagent_actions:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Service, or to generate\n    automated searches, requests,\
  \ or queries to (or to strip, scrape, or mine data from) the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://hidratespark.com/llms.txt\n  x-probed: https://hidratespark.com\n"
source_yaml_url: https://artifacts.apis.io/hidrate/ai-preferences/hidrate-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Hidrate's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Smart Water Bottle
- Hydration
- Consumer Hardware
- Wearables
- Health and Fitness
- Bluetooth
- IoT
- E-Commerce
- Shopify
---
