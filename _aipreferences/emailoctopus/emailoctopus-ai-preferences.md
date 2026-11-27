---
api_specs:
- filename: emailoctopus-automation-api-openapi.yml
  format: yaml
  label: EmailOctopus Automation API
  slug: emailoctopus-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailoctopus/openapi/emailoctopus-automation-api-openapi.yml
- filename: emailoctopus-campaign-api-openapi.yml
  format: yaml
  label: EmailOctopus Campaign API
  slug: emailoctopus-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailoctopus/openapi/emailoctopus-campaign-api-openapi.yml
- filename: emailoctopus-contact-api-openapi.yml
  format: yaml
  label: EmailOctopus Contact API
  slug: emailoctopus-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailoctopus/openapi/emailoctopus-contact-api-openapi.yml
- filename: emailoctopus-field-api-openapi.yml
  format: yaml
  label: EmailOctopus Field API
  slug: emailoctopus-field-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailoctopus/openapi/emailoctopus-field-api-openapi.yml
- filename: emailoctopus-list-api-openapi.yml
  format: yaml
  label: EmailOctopus List API
  slug: emailoctopus-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailoctopus/openapi/emailoctopus-list-api-openapi.yml
- filename: emailoctopus-tag-api-openapi.yml
  format: yaml
  label: EmailOctopus Tag API
  slug: emailoctopus-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailoctopus/openapi/emailoctopus-tag-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: make any automated use of the Service, other than via our published APIs in accordance with the Documentation and any rate limits we publish
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: 'we use artificial intelligence and machine learning technologies ( AI ) in the following ways: (a) to moderate Content created in or sent through the Platform'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://emailoctopus.com
  train_ai:
    stance: prohibited
    text: We do not use your Input, Output, User Data or Contact data to train or fine-tune any generally available AI model
  train_genai:
    stance: prohibited
    text: We do not use your Input, Output, User Data or Contact data to train or fine-tune any generally available AI model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: EmailOctopus
provenance_date: '2026-11-09'
provider_name: EmailOctopus
provider_slug: emailoctopus
slug: emailoctopus-ai-preferences
source_date: '2026-11-09'
source_filename: emailoctopus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://emailoctopus.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: EmailOctopus\naid: emailoctopus\nurl: https://emailoctopus.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: We do not use your Input, Output, User Data or Contact data to train or fine-tune any generally available\n    AI model\ntrain_genai:\n  stance: prohibited\n  text: We do not use your Input, Output, User Data or Contact data to train or fine-tune any generally available\n    AI model\nai_use:\n  stance: conditional\n  text: 'we use artificial intelligence and machine learning technologies ( AI ) in the following ways: (a) to moderate\n    Content\
  \ created in or sent through the Platform'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: make any automated use of the Service, other than via our published APIs in accordance with the Documentation\n    and any rate limits we publish\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://emailoctopus.com\n"
source_yaml_url: https://artifacts.apis.io/emailoctopus/ai-preferences/emailoctopus-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from EmailOctopus's own page on 2026-11-09.
synthetic: false
tags:
- Email
- Email Marketing
- Newsletters
- Campaigns
- Automation
- Contacts
- List
- Marketing
- Webhook
- Transactional Email
- Subscriber Management
- Reporting
---
