---
api_specs:
- filename: bulksms-attachments-api-openapi.yml
  format: yaml
  label: BulkSMS Attachments API
  slug: bulksms-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulksms/openapi/bulksms-attachments-api-openapi.yml
- filename: bulksms-blocked-numbers-api-openapi.yml
  format: yaml
  label: BulkSMS Blocked Numbers API
  slug: bulksms-blocked-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulksms/openapi/bulksms-blocked-numbers-api-openapi.yml
- filename: bulksms-credits-api-openapi.yml
  format: yaml
  label: BulkSMS Credits API
  slug: bulksms-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulksms/openapi/bulksms-credits-api-openapi.yml
- filename: bulksms-message-api-openapi.yml
  format: yaml
  label: BulkSMS Message API
  slug: bulksms-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulksms/openapi/bulksms-message-api-openapi.yml
- filename: bulksms-profile-api-openapi.yml
  format: yaml
  label: BulkSMS Profile API
  slug: bulksms-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulksms/openapi/bulksms-profile-api-openapi.yml
- filename: bulksms-webhooks-api-openapi.yml
  format: yaml
  label: BulkSMS Webhooks API
  slug: bulksms-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulksms/openapi/bulksms-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: no person may use or attempt to use any technology or applications (including web crawlers, robots or web spiders) to search, collect or copy content from the Website for any purpose whatsoever, without the prior written consent of BulkSMS.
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
    llms_txt_url: https://www.bulksms.com/llms.txt
    x-probed: https://www.bulksms.com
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
name: BulkSMS
provenance_date: '2026-11-09'
provider_name: BulkSMS
provider_slug: bulksms
slug: bulksms-ai-preferences
source_date: '2026-11-09'
source_filename: bulksms-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bulksms.com/company/terms-and-conditions.htm
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BulkSMS\naid: bulksms\nurl: https://www.bulksms.com/company/terms-and-conditions.htm\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: no person may use or attempt to use any technology or applications (including web crawlers, robots or web\n    spiders) to search, collect or copy content from the Website for any purpose whatsoever, without the prior written\n    consent of BulkSMS.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.bulksms.com/llms.txt\n  x-probed: https://www.bulksms.com\n"
source_yaml_url: https://artifacts.apis.io/bulksms/ai-preferences/bulksms-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from BulkSMS's own page on 2026-11-09.
synthetic: false
tags:
- SMS
- Messaging
- Communications
- Business
- Bulk SMS
---
