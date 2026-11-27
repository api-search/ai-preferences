---
api_specs:
- filename: sendsonar-com-accounts-api-openapi.yml
  format: yaml
  label: Sonar Accounts API
  slug: sendsonar-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-accounts-api-openapi.yml
- filename: sendsonar-com-campaigns-api-openapi.yml
  format: yaml
  label: Sonar Campaigns API
  slug: sendsonar-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-campaigns-api-openapi.yml
- filename: sendsonar-com-conversations-api-openapi.yml
  format: yaml
  label: Sonar Conversations API
  slug: sendsonar-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-conversations-api-openapi.yml
- filename: sendsonar-com-customers-api-openapi.yml
  format: yaml
  label: Sonar Customers API
  slug: sendsonar-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-customers-api-openapi.yml
- filename: sendsonar-com-events-api-openapi.yml
  format: yaml
  label: Sonar Events API
  slug: sendsonar-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-events-api-openapi.yml
- filename: sendsonar-com-messages-api-openapi.yml
  format: yaml
  label: Sonar Messages API
  slug: sendsonar-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-messages-api-openapi.yml
- filename: sendsonar-com-phone-numbers-api-openapi.yml
  format: yaml
  label: Sonar Phone Numbers API
  slug: sendsonar-com-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-phone-numbers-api-openapi.yml
- filename: sendsonar-com-roles-api-openapi.yml
  format: yaml
  label: Sonar Roles API
  slug: sendsonar-com-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-roles-api-openapi.yml
- filename: sendsonar-com-users-api-openapi.yml
  format: yaml
  label: Sonar Users API
  slug: sendsonar-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-users-api-openapi.yml
- filename: sendsonar-com-webhooks-api-openapi.yml
  format: yaml
  label: Sonar Webhooks API
  slug: sendsonar-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You agree not to crawl, spider, scrape, or otherwise deploy automated agents or other technology to collect, harvest, mine, or otherwise interact with this site, unless you a) uniquely identify your technology by means of the user-agent field in every request header, b) provide a clear point of contact for the operation of those systems and c) follow standard robots.txt and other standard crawler-management policies.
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
    x-probed: https://sendsonar.com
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
name: Sonar
provenance_date: '2026-11-10'
provider_name: Sonar
provider_slug: sendsonar-com
slug: sendsonar-com-ai-preferences
source_date: '2026-11-10'
source_filename: sendsonar-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sendsonar.com/terms-of-use.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sonar\naid: sendsonar-com\nurl: https://sendsonar.com/terms-of-use.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You agree not to crawl, spider, scrape, or otherwise deploy automated agents or other technology to collect,\n    harvest, mine, or otherwise interact with this site, unless you a) uniquely identify your technology by means\n    of the user-agent field in every request header,\
  \ b) provide a clear point of contact for the operation of those\n    systems and c) follow standard robots.txt and other standard crawler-management policies.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://sendsonar.com\n"
source_yaml_url: https://artifacts.apis.io/sendsonar-com/ai-preferences/sendsonar-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Sonar's own page on 2026-11-10.
synthetic: false
tags:
- Company
- SMS
- Messaging
- Sales
- Automation
---
