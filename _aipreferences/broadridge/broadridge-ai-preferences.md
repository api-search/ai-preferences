---
api_specs:
- filename: broadridge-accounts-api-openapi.yml
  format: yaml
  label: broadridge Accounts API
  slug: broadridge-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadridge/openapi/broadridge-accounts-api-openapi.yml
- filename: broadridge-performance-api-openapi.yml
  format: yaml
  label: broadridge Performance API
  slug: broadridge-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadridge/openapi/broadridge-performance-api-openapi.yml
- filename: broadridge-positions-api-openapi.yml
  format: yaml
  label: broadridge Positions API
  slug: broadridge-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadridge/openapi/broadridge-positions-api-openapi.yml
- filename: broadridge-transactions-api-openapi.yml
  format: yaml
  label: broadridge Transactions API
  slug: broadridge-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadridge/openapi/broadridge-transactions-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use any "deep-link", "page-scrape", "robot", "spider" or other automatic device, program, algorithm or methodology, or any similar or equivalent manual process, to access, acquire, copy or monitor any portion of any Site or any Site Content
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
    llms_txt_url: https://www.broadridge.com/llms.txt
    x-probed: https://www.broadridge.com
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
name: Broadridge
provenance_date: '2026-11-09'
provider_name: Broadridge
provider_slug: broadridge
slug: broadridge-ai-preferences
source_date: '2026-11-09'
source_filename: broadridge-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.broadridge.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Broadridge\naid: broadridge\nurl: https://www.broadridge.com/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use any \"deep-link\", \"page-scrape\", \"robot\", \"spider\" or other automatic device, program, algorithm\n    or methodology, or any similar or equivalent manual process, to access, acquire, copy or monitor any portion\n    of any Site or any Site Content\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.broadridge.com/llms.txt\n  x-probed: https://www.broadridge.com\n"
source_yaml_url: https://artifacts.apis.io/broadridge/ai-preferences/broadridge-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Broadridge's own page on 2026-11-09.
synthetic: false
tags:
- Fortune 1000
- Wealth Management
---
