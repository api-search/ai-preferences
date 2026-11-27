---
api_specs:
- filename: clarify-activities-api-openapi.yml
  format: yaml
  label: Clarify Activities API
  slug: clarify-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-activities-api-openapi.yml
- filename: clarify-campaigns-api-openapi.yml
  format: yaml
  label: Clarify Campaigns API
  slug: clarify-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-campaigns-api-openapi.yml
- filename: clarify-comments-api-openapi.yml
  format: yaml
  label: Clarify Comments API
  slug: clarify-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-comments-api-openapi.yml
- filename: clarify-invitations-api-openapi.yml
  format: yaml
  label: Clarify Invitations API
  slug: clarify-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-invitations-api-openapi.yml
- filename: clarify-layouts-api-openapi.yml
  format: yaml
  label: Clarify Layouts API
  slug: clarify-layouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-layouts-api-openapi.yml
- filename: clarify-listrows-api-openapi.yml
  format: yaml
  label: Clarify List Rows API
  slug: clarify-listrows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-listrows-api-openapi.yml
- filename: clarify-lists-api-openapi.yml
  format: yaml
  label: Clarify Lists API
  slug: clarify-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-lists-api-openapi.yml
- filename: clarify-meetingrecordings-api-openapi.yml
  format: yaml
  label: Clarify Meeting Recordings API
  slug: clarify-meetingrecordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-meetingrecordings-api-openapi.yml
- filename: clarify-objectaccess-api-openapi.yml
  format: yaml
  label: Clarify Object Access API
  slug: clarify-objectaccess-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-objectaccess-api-openapi.yml
- filename: clarify-recordaccess-api-openapi.yml
  format: yaml
  label: Clarify Record Access API
  slug: clarify-recordaccess-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-recordaccess-api-openapi.yml
- filename: clarify-recordattachments-api-openapi.yml
  format: yaml
  label: Clarify Record Attachments API
  slug: clarify-recordattachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-recordattachments-api-openapi.yml
- filename: clarify-recordrelationships-api-openapi.yml
  format: yaml
  label: Clarify Record Relationships API
  slug: clarify-recordrelationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-recordrelationships-api-openapi.yml
- filename: clarify-records-api-openapi.yml
  format: yaml
  label: Clarify Records API
  slug: clarify-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-records-api-openapi.yml
- filename: clarify-resources-api-openapi.yml
  format: yaml
  label: Clarify Resources API
  slug: clarify-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-resources-api-openapi.yml
- filename: clarify-schemas-api-openapi.yml
  format: yaml
  label: Clarify Schemas API
  slug: clarify-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-schemas-api-openapi.yml
- filename: clarify-users-api-openapi.yml
  format: yaml
  label: Clarify Users API
  slug: clarify-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-users-api-openapi.yml
- filename: clarify-workflows-api-openapi.yml
  format: yaml
  label: Clarify Workflows API
  slug: clarify-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-workflows-api-openapi.yml
- filename: clarify-workspacesettings-api-openapi.yml
  format: yaml
  label: Clarify Workspace Settings API
  slug: clarify-workspacesettings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-workspacesettings-api-openapi.yml
- filename: clarify-api-keys-api-openapi.yml
  format: yaml
  label: Clarify API Keys API
  slug: clarify-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarify/openapi/clarify-api-keys-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any robot, spider, scraper, off-line reader, data mining tool, data gathering or extraction tool, or any other automated means to access the Service in a manner that sends more request messages to the servers running the Service than a human can reasonably produce in the same period of time
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: indexing, embedding, or summarizing your User Content to provide the Service
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.clarify.ai/llms.txt
    x-probed: https://www.clarify.ai
  train_ai:
    stance: prohibited
    text: use any content available on or via the Service (including any caption information, keywords, or other metadata) for any machine learning and/or artificial intelligence training or development purposes
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Clarify
provenance_date: '2026-11-09'
provider_name: Clarify
provider_slug: clarify
slug: clarify-ai-preferences
source_date: '2026-11-09'
source_filename: clarify-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.clarify.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Clarify\naid: clarify\nurl: https://www.clarify.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use any content available on or via the Service (including any caption information, keywords, or other metadata)\n    for any machine learning and/or artificial intelligence training or development purposes\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: indexing, embedding, or summarizing your User Content to provide the Service\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text:\
  \ use any robot, spider, scraper, off-line reader, data mining tool, data gathering or extraction tool, or\n    any other automated means to access the Service in a manner that sends more request messages to the servers\n    running the Service than a human can reasonably produce in the same period of time\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.clarify.ai/llms.txt\n  x-probed: https://www.clarify.ai\n"
source_yaml_url: https://artifacts.apis.io/clarify/ai-preferences/clarify-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Clarify's own page on 2026-11-09.
synthetic: false
tags:
- Company
- CRM
- Artificial Intelligence
- Automation
- Sales
---
