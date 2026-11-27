---
api_specs:
- filename: cloudtalk-agents-api-openapi.yml
  format: yaml
  label: CloudTalk Agents API
  slug: cloudtalk-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-agents-api-openapi.yml
- filename: cloudtalk-bulks-api-openapi.yml
  format: yaml
  label: CloudTalk Bulks API
  slug: cloudtalk-bulks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-bulks-api-openapi.yml
- filename: cloudtalk-calls-api-openapi.yml
  format: yaml
  label: CloudTalk Calls API
  slug: cloudtalk-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-calls-api-openapi.yml
- filename: cloudtalk-campaigns-api-openapi.yml
  format: yaml
  label: CloudTalk Campaigns API
  slug: cloudtalk-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-campaigns-api-openapi.yml
- filename: cloudtalk-contacts-api-openapi.yml
  format: yaml
  label: CloudTalk Contacts API
  slug: cloudtalk-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-contacts-api-openapi.yml
- filename: cloudtalk-conversation-intelligence-api-openapi.yml
  format: yaml
  label: CloudTalk Conversation Intelligence API
  slug: cloudtalk-conversation-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-conversation-intelligence-api-openapi.yml
- filename: cloudtalk-cuecard-api-openapi.yml
  format: yaml
  label: CloudTalk CueCard API
  slug: cloudtalk-cuecard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-cuecard-api-openapi.yml
- filename: cloudtalk-groups-api-openapi.yml
  format: yaml
  label: CloudTalk Groups API
  slug: cloudtalk-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-groups-api-openapi.yml
- filename: cloudtalk-numbers-api-openapi.yml
  format: yaml
  label: CloudTalk Numbers API
  slug: cloudtalk-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-numbers-api-openapi.yml
- filename: cloudtalk-sms-api-openapi.yml
  format: yaml
  label: CloudTalk Sms API
  slug: cloudtalk-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-sms-api-openapi.yml
- filename: cloudtalk-voiceagent-api-openapi.yml
  format: yaml
  label: CloudTalk VoiceAgent API
  slug: cloudtalk-voiceagent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-voiceagent-api-openapi.yml
- filename: cloudtalk-contact-tags-api-openapi.yml
  format: yaml
  label: CloudTalk Contact tags API
  slug: cloudtalk-contact-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-contact-tags-api-openapi.yml
- filename: cloudtalk-dialer-api-openapi.yml
  format: yaml
  label: CloudTalk Dialer API
  slug: cloudtalk-dialer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-dialer-api-openapi.yml
- filename: cloudtalk-utilities-api-openapi.yml
  format: yaml
  label: CloudTalk Utilities API
  slug: cloudtalk-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-utilities-api-openapi.yml
- filename: cloudtalk-webhooks-api-openapi.yml
  format: yaml
  label: CloudTalk Webhooks API
  slug: cloudtalk-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-webhooks-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: CloudTalk AI Voice Agent serves as an automated, intelligent assistant that can be utilized by the Customer to contact third parties on behalf of the Customers.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: CloudTalk offers its Customers the optional use of Artificial Intelligence (AI) Features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.cloudtalk.io
  train_ai:
    stance: prohibited
    text: CloudTalk does not permit its third-party Subprocessors of CloudTalk AI Features to use the Customer Data to train their Al models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CloudTalk
provenance_date: '2026-11-09'
provider_name: CloudTalk
provider_slug: cloudtalk
slug: cloudtalk-ai-preferences
source_date: '2026-11-09'
source_filename: cloudtalk-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cloudtalk.io/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CloudTalk\naid: cloudtalk\nurl: https://www.cloudtalk.io/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: CloudTalk does not permit its third-party Subprocessors of CloudTalk AI Features to use the Customer Data\n    to train their Al models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: CloudTalk offers its Customers the optional use of Artificial Intelligence (AI) Features\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: CloudTalk AI Voice Agent serves as\
  \ an automated, intelligent assistant that can be utilized by the Customer\n    to contact third parties on behalf of the Customers.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.cloudtalk.io\n"
source_yaml_url: https://artifacts.apis.io/cloudtalk/ai-preferences/cloudtalk-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from CloudTalk's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Communications
- Voice
- VoIP
- Call Center
- Contact Center
- CCaaS
- Telephony
- SMS
- Conversation Intelligence
---
