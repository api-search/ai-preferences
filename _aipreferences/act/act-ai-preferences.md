---
api_specs:
- filename: v1
  format: yaml
  label: Act! Web API
  slug: web-api
  spec_type: OpenAPI
  url: https://apimta.act.com/act.web.api/swagger/docs/v1
- filename: act-activityseries-api-openapi.yml
  format: yaml
  label: Act! CRM Activity Series API
  slug: act-activityseries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/act/openapi/act-activityseries-api-openapi.yml
- filename: act-historytypes-api-openapi.yml
  format: yaml
  label: Act! CRM History Types API
  slug: act-historytypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/act/openapi/act-historytypes-api-openapi.yml
- filename: act-marketingautomations-api-openapi.yml
  format: yaml
  label: Act! CRM Marketing Automations API
  slug: act-marketingautomations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/act/openapi/act-marketingautomations-api-openapi.yml
- filename: act-metadatainfo-api-openapi.yml
  format: yaml
  label: Act! CRM Metadata Info API
  slug: act-metadatainfo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/act/openapi/act-metadatainfo-api-openapi.yml
- filename: act-secondarycontacts-api-openapi.yml
  format: yaml
  label: Act! CRM Secondary Contacts API
  slug: act-secondarycontacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/act/openapi/act-secondarycontacts-api-openapi.yml
- filename: act-supplementalfiles-api-openapi.yml
  format: yaml
  label: Act! CRM Supplemental Files API
  slug: act-supplementalfiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/act/openapi/act-supplementalfiles-api-openapi.yml
- filename: act-custom-entities-api-openapi.yml
  format: yaml
  label: Act! CRM Custom Entities API
  slug: act-custom-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/act/openapi/act-custom-entities-api-openapi.yml
- filename: act-document-types-api-openapi.yml
  format: yaml
  label: Act! CRM Document Types API
  slug: act-document-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/act/openapi/act-document-types-api-openapi.yml
- filename: act-sync-data-api-openapi.yml
  format: yaml
  label: Act! CRM Sync Data API
  slug: act-sync-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/act/openapi/act-sync-data-api-openapi.yml
- filename: act-task-types-api-openapi.yml
  format: yaml
  label: Act! CRM Task Types API
  slug: act-task-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/act/openapi/act-task-types-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automated scripts to collect information from or otherwise interact with the Site, Services or any Software
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Where You use AI Features, You further grant Act! the right to transmit Your Content to Act!’s AI Service Providers for the sole purpose of generating AI Output as described in the AI Services Addendum.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.act.com/llms.txt
    x-probed: https://www.act.com
  train_ai:
    stance: prohibited
    text: Act! does not use Your Content for Model Training (as defined in the AI Services Addendum).
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Act! CRM
provenance_date: '2026-11-09'
provider_name: Act! CRM
provider_slug: act
slug: act-ai-preferences
source_date: '2026-11-09'
source_filename: act-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.act.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Act! CRM\naid: act\nurl: https://www.act.com/legal/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Act! does not use Your Content for Model Training (as defined in the AI Services Addendum).\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Where You use AI Features, You further grant Act! the right to transmit Your Content to Act!’s AI Service\n    Providers for the sole purpose of generating AI Output as described in the AI Services Addendum.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: use automated scripts to collect information from or otherwise interact with the Site, Services or any Software\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.act.com/llms.txt\n  x-probed: https://www.act.com\n"
source_yaml_url: https://artifacts.apis.io/act/ai-preferences/act-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Act! CRM's own page on 2026-11-09.
synthetic: false
tags:
- CRM
- Marketing Automation
- Contact Management
- Sales
- Opportunity Management
- OData
- Small Business
---
