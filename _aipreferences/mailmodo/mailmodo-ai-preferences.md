---
api_specs:
- filename: mailmodo-campaigns-api-openapi.yml
  format: yaml
  label: Mailmodo Campaigns API
  slug: mailmodo-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailmodo/openapi/mailmodo-campaigns-api-openapi.yml
- filename: mailmodo-contact-lists-api-openapi.yml
  format: yaml
  label: Mailmodo Contact Lists API
  slug: mailmodo-contact-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailmodo/openapi/mailmodo-contact-lists-api-openapi.yml
- filename: mailmodo-contacts-api-openapi.yml
  format: yaml
  label: Mailmodo Contacts API
  slug: mailmodo-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailmodo/openapi/mailmodo-contacts-api-openapi.yml
- filename: mailmodo-events-api-openapi.yml
  format: yaml
  label: Mailmodo Events API
  slug: mailmodo-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailmodo/openapi/mailmodo-events-api-openapi.yml
- filename: mailmodo-templates-api-openapi.yml
  format: yaml
  label: Mailmodo Templates API
  slug: mailmodo-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailmodo/openapi/mailmodo-templates-api-openapi.yml
- filename: mailmodo-addevent-api-openapi.yml
  format: yaml
  label: Mailmodo Add Event API
  slug: mailmodo-addevent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailmodo/openapi/mailmodo-addevent-api-openapi.yml
- filename: mailmodo-addtolist-api-openapi.yml
  format: yaml
  label: Mailmodo Add To List API
  slug: mailmodo-addtolist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailmodo/openapi/mailmodo-addtolist-api-openapi.yml
- filename: mailmodo-bulktriggercampaign-api-openapi.yml
  format: yaml
  label: Mailmodo Bulktrigger Campaign API
  slug: mailmodo-bulktriggercampaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailmodo/openapi/mailmodo-bulktriggercampaign-api-openapi.yml
- filename: mailmodo-getallcontactlists-api-openapi.yml
  format: yaml
  label: Mailmodo Get All Contact Lists API
  slug: mailmodo-getallcontactlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailmodo/openapi/mailmodo-getallcontactlists-api-openapi.yml
- filename: mailmodo-getalltemplates-api-openapi.yml
  format: yaml
  label: Mailmodo Get All Templates API
  slug: mailmodo-getalltemplates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailmodo/openapi/mailmodo-getalltemplates-api-openapi.yml
- filename: mailmodo-getcontactdetails-api-openapi.yml
  format: yaml
  label: Mailmodo Get Contact Details API
  slug: mailmodo-getcontactdetails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailmodo/openapi/mailmodo-getcontactdetails-api-openapi.yml
- filename: mailmodo-hooks-api-openapi.yml
  format: yaml
  label: Mailmodo Hooks API
  slug: mailmodo-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailmodo/openapi/mailmodo-hooks-api-openapi.yml
- filename: mailmodo-removefromlist-api-openapi.yml
  format: yaml
  label: Mailmodo Remove From List API
  slug: mailmodo-removefromlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailmodo/openapi/mailmodo-removefromlist-api-openapi.yml
- filename: mailmodo-triggercampaign-api-openapi.yml
  format: yaml
  label: Mailmodo Trigger Campaign API
  slug: mailmodo-triggercampaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailmodo/openapi/mailmodo-triggercampaign-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access Service for any purpose, including monitoring or copying any of the material on Service.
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
    llms_txt_url: https://www.mailmodo.com/llms.txt
    x-probed: https://www.mailmodo.com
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
name: Mailmodo
provenance_date: '2026-11-10'
provider_name: Mailmodo
provider_slug: mailmodo
slug: mailmodo-ai-preferences
source_date: '2026-11-10'
source_filename: mailmodo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mailmodo.com/gdpr/termsandconditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mailmodo\naid: mailmodo\nurl: https://www.mailmodo.com/gdpr/termsandconditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means to access Service for any purpose, including\n    monitoring or copying any of the material on Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.mailmodo.com/llms.txt\n  x-probed: https://www.mailmodo.com\n"
source_yaml_url: https://artifacts.apis.io/mailmodo/ai-preferences/mailmodo-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Mailmodo's own page on 2026-11-10.
synthetic: false
tags:
- Email
- Interactive Email
- AMP for Email
- Marketing Automation
- Transactional Email
- Campaigns
- Journeys
- Customer Engagement
---
