---
api_specs:
- filename: engagespark-balance-api-openapi.yml
  format: yaml
  label: engageSPARK Balance API
  slug: engagespark-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engagespark/openapi/engagespark-balance-api-openapi.yml
- filename: engagespark-campaigns-api-openapi.yml
  format: yaml
  label: engageSPARK Campaigns API
  slug: engagespark-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engagespark/openapi/engagespark-campaigns-api-openapi.yml
- filename: engagespark-contacts-api-openapi.yml
  format: yaml
  label: engageSPARK Contacts API
  slug: engagespark-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engagespark/openapi/engagespark-contacts-api-openapi.yml
- filename: engagespark-files-api-openapi.yml
  format: yaml
  label: engageSPARK Files API
  slug: engagespark-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engagespark/openapi/engagespark-files-api-openapi.yml
- filename: engagespark-sms-api-openapi.yml
  format: yaml
  label: engageSPARK SMS API
  slug: engagespark-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engagespark/openapi/engagespark-sms-api-openapi.yml
- filename: engagespark-top-up-api-openapi.yml
  format: yaml
  label: engageSPARK Top-Up API
  slug: engagespark-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engagespark/openapi/engagespark-top-up-api-openapi.yml
- filename: engagespark-whats-app-api-openapi.yml
  format: yaml
  label: engageSPARK Whats App API
  slug: engagespark-whats-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engagespark/openapi/engagespark-whats-app-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Access or search the Service by any means (automated or otherwise) other than through our published interfaces (crawling is permitted in accordance with our robots.txt; scraping is prohibited);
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
    llms_txt_url: https://www.engagespark.com/llms.txt
    x-probed: https://engagespark.com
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
name: engageSPARK
provenance_date: '2026-11-09'
provider_name: engageSPARK
provider_slug: engagespark
slug: engagespark-ai-preferences
source_date: '2026-11-09'
source_filename: engagespark-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.engagespark.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: engageSPARK\naid: engagespark\nurl: https://www.engagespark.com/legal/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Access or search the Service by any means (automated or otherwise) other than through our published interfaces\n    (crawling is permitted in accordance with our robots.txt; scraping is prohibited);\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.engagespark.com/llms.txt\n  x-probed: https://engagespark.com\n"
source_yaml_url: https://artifacts.apis.io/engagespark/ai-preferences/engagespark-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from engageSPARK's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Messaging
- SMS
- Voice
- WhatsApp
- Airtime
- Communications
- CPaaS
- Surveys
- International Development
---
