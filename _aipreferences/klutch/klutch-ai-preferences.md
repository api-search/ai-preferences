---
api_specs:
- filename: postman.yaml
  format: yaml
  label: Klutch Public API
  slug: klutch-public-api
  spec_type: Postman
  url: https://api-docs.klutchcard.com/
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated tools, bots, or scripts to interact with the Services without our express written permission;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: use the Service in conjunction with automated purchasing software programs;
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://klutchcard.com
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
name: Klutch
provenance_date: '2026-11-09'
provider_name: Klutch
provider_slug: klutch
slug: klutch-ai-preferences
source_date: '2026-11-09'
source_filename: klutch-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.klutchcard.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Klutch\naid: klutch\nurl: https://www.klutchcard.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated tools, bots, or scripts to interact with the Services without our express written permission;\nagent_purchases:\n  stance: prohibited\n  text: use the Service in conjunction with automated purchasing software programs;\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://klutchcard.com\n"
source_yaml_url: https://artifacts.apis.io/klutch/ai-preferences/klutch-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from Klutch's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Financial Services
- Fintech
- Credit Cards
- Payments
- Card Issuing
- Virtual Cards
- Transaction
- Spend Management
- Personal Finance
- GraphQL
- Embedded Finance
- Agents
---
