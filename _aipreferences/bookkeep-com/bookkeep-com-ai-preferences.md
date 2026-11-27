---
api_specs:
- filename: bookkeep-com-entities-api-openapi.yml
  format: yaml
  label: Bookkeep.com Entities API
  slug: bookkeep-com-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookkeep-com/openapi/bookkeep-com-entities-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: engage in or use any data mining, robots, scraping, or similar data gathering or extraction methods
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
    llms_txt_url: https://bookkeep-llms.s3.us-east-1.amazonaws.com/llms.txt
    x-probed: https://www.bookkeep.com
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
name: Bookkeep.com
provenance_date: '2026-11-09'
provider_name: Bookkeep.com
provider_slug: bookkeep-com
slug: bookkeep-com-ai-preferences
source_date: '2026-11-09'
source_filename: bookkeep-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bookkeep.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bookkeep.com\naid: bookkeep-com\nurl: https://www.bookkeep.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: engage in or use any data mining, robots, scraping, or similar data gathering or extraction methods\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bookkeep-llms.s3.us-east-1.amazonaws.com/llms.txt\n\
  \  x-probed: https://www.bookkeep.com\n"
source_yaml_url: https://artifacts.apis.io/bookkeep-com/ai-preferences/bookkeep-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Bookkeep.com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Accounting
- Automation
- Shopify
- E-Commerce
- Integration
---
