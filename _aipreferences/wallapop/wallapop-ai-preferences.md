---
api_specs:
- filename: wallapop-categories-api-openapi.yml
  format: yaml
  label: Wallapop Categories API
  slug: wallapop-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallapop/openapi/wallapop-categories-api-openapi.yml
- filename: wallapop-delivery-api-openapi.yml
  format: yaml
  label: Wallapop Delivery API
  slug: wallapop-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallapop/openapi/wallapop-delivery-api-openapi.yml
- filename: wallapop-disputes-api-openapi.yml
  format: yaml
  label: Wallapop Disputes API
  slug: wallapop-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallapop/openapi/wallapop-disputes-api-openapi.yml
- filename: wallapop-items-api-openapi.yml
  format: yaml
  label: Wallapop Items API
  slug: wallapop-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallapop/openapi/wallapop-items-api-openapi.yml
- filename: wallapop-transactions-api-openapi.yml
  format: yaml
  label: Wallapop Transactions API
  slug: wallapop-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallapop/openapi/wallapop-transactions-api-openapi.yml
- filename: wallapop-webhooks-api-openapi.yml
  format: yaml
  label: Wallapop Webhooks API
  slug: wallapop-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallapop/openapi/wallapop-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'Do not systematically extract or reuse part or all of the Platform’s content without our express written consent. In particular, the following are not permitted: (i) the use of search tools or bots, or (ii) data extraction (whether on one or more occasions or on a large scale – data mining).'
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
    x-probed: https://www.wallapop.com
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
name: Wallapop
provenance_date: '2026-11-10'
provider_name: Wallapop
provider_slug: wallapop
slug: wallapop-ai-preferences
source_date: '2026-11-10'
source_filename: wallapop-ai-preferences.yml
source_heading: AI Preferences
source_page: https://about.wallapop.com/en/legal-terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wallapop\naid: wallapop\nurl: https://about.wallapop.com/en/legal-terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'Do not systematically extract or reuse part or all of the Platform’s content without our express written\n    consent. In particular, the following are not permitted: (i) the use of search tools or bots, or (ii) data extraction\n    (whether\
  \ on one or more occasions or on a large scale – data mining).'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.wallapop.com\n"
source_yaml_url: https://artifacts.apis.io/wallapop/ai-preferences/wallapop-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Wallapop's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Marketplace
- E-Commerce
- Secondhand
- Classifieds
- Shipping
- Webhook
---
