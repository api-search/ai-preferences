---
api_specs:
- filename: sendlane-automations-api-openapi.yml
  format: yaml
  label: Sendlane Automations API
  slug: sendlane-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-automations-api-openapi.yml
- filename: sendlane-campaigns-api-openapi.yml
  format: yaml
  label: Sendlane Campaigns API
  slug: sendlane-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-campaigns-api-openapi.yml
- filename: sendlane-contacts-api-openapi.yml
  format: yaml
  label: Sendlane Contacts API
  slug: sendlane-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-contacts-api-openapi.yml
- filename: sendlane-custom-fields-api-openapi.yml
  format: yaml
  label: Sendlane Custom Fields API
  slug: sendlane-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-custom-fields-api-openapi.yml
- filename: sendlane-custom-integration-events-api-openapi.yml
  format: yaml
  label: Sendlane Custom Integration Events API
  slug: sendlane-custom-integration-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-custom-integration-events-api-openapi.yml
- filename: sendlane-custom-integration-webhooks-api-openapi.yml
  format: yaml
  label: Sendlane Custom Integration Webhooks API
  slug: sendlane-custom-integration-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-custom-integration-webhooks-api-openapi.yml
- filename: sendlane-custom-integrations-api-openapi.yml
  format: yaml
  label: Sendlane Custom Integrations API
  slug: sendlane-custom-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-custom-integrations-api-openapi.yml
- filename: sendlane-list-contacts-api-openapi.yml
  format: yaml
  label: Sendlane List Contacts API
  slug: sendlane-list-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-list-contacts-api-openapi.yml
- filename: sendlane-lists-api-openapi.yml
  format: yaml
  label: Sendlane Lists API
  slug: sendlane-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-lists-api-openapi.yml
- filename: sendlane-segments-api-openapi.yml
  format: yaml
  label: Sendlane Segments API
  slug: sendlane-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-segments-api-openapi.yml
- filename: sendlane-senders-api-openapi.yml
  format: yaml
  label: Sendlane Senders API
  slug: sendlane-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-senders-api-openapi.yml
- filename: sendlane-sms-api-openapi.yml
  format: yaml
  label: Sendlane SMS API
  slug: sendlane-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-sms-api-openapi.yml
- filename: sendlane-suppression-api-openapi.yml
  format: yaml
  label: Sendlane Suppression API
  slug: sendlane-suppression-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-suppression-api-openapi.yml
- filename: sendlane-tags-api-openapi.yml
  format: yaml
  label: Sendlane Tags API
  slug: sendlane-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-tags-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: “crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Services or Content (through use of manual or automated means);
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
    x-probed: https://www.sendlane.com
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
name: Sendlane
provenance_date: '2026-11-10'
provider_name: Sendlane
provider_slug: sendlane
slug: sendlane-ai-preferences
source_date: '2026-11-10'
source_filename: sendlane-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sendlane.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sendlane\naid: sendlane\nurl: https://www.sendlane.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: “crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Services or Content (through\n    use of manual or automated means);\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://www.sendlane.com\n"
source_yaml_url: https://artifacts.apis.io/sendlane/ai-preferences/sendlane-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Sendlane's own page on 2026-11-10.
synthetic: false
tags:
- Email Marketing
- SMS Marketing
- E-Commerce
- Marketing Automation
- Contacts
- Campaigns
- Segmentation
- Consent Management
- Suppression
- Event Tracking
- Revenue Attribution
---
