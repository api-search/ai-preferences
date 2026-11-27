---
api_specs:
- filename: huddlekit-account-api-openapi.yml
  format: yaml
  label: Huddlekit Account API
  slug: huddlekit-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huddlekit/openapi/huddlekit-account-api-openapi.yml
- filename: huddlekit-comments-api-openapi.yml
  format: yaml
  label: Huddlekit Comments API
  slug: huddlekit-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huddlekit/openapi/huddlekit-comments-api-openapi.yml
- filename: huddlekit-events-api-openapi.yml
  format: yaml
  label: Huddlekit Events API
  slug: huddlekit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huddlekit/openapi/huddlekit-events-api-openapi.yml
- filename: huddlekit-projects-api-openapi.yml
  format: yaml
  label: Huddlekit Projects API
  slug: huddlekit-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huddlekit/openapi/huddlekit-projects-api-openapi.yml
- filename: huddlekit-webhook-events-api-openapi.yml
  format: yaml
  label: Huddlekit Webhook events API
  slug: huddlekit-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huddlekit/openapi/huddlekit-webhook-events-api-openapi.yml
- filename: huddlekit-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Huddlekit Webhook subscriptions API
  slug: huddlekit-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huddlekit/openapi/huddlekit-webhook-subscriptions-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated tools (bots, scrapers, spiders) to access or interact with the Service
  agent_onboarding:
    stance: conditional
    text: automated or programmatic creation of projects or guests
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
    llms_txt_url: https://huddlekit.com/llms.txt
    x-probed: https://huddlekit.com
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
name: Huddlekit
provenance_date: '2026-11-09'
provider_name: Huddlekit
provider_slug: huddlekit
slug: huddlekit-ai-preferences
source_date: '2026-11-09'
source_filename: huddlekit-ai-preferences.yml
source_heading: AI Preferences
source_page: https://huddlekit.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Huddlekit\naid: huddlekit\nurl: https://huddlekit.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: automated or programmatic creation of projects or guests\nagent_actions:\n  stance: prohibited\n  text: Use automated tools (bots, scrapers, spiders) to access or interact with the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://huddlekit.com/llms.txt\n\
  \  x-probed: https://huddlekit.com\n"
source_yaml_url: https://artifacts.apis.io/huddlekit/ai-preferences/huddlekit-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Huddlekit's own page on 2026-11-09.
synthetic: false
tags:
- Visual Annotation
- Website Feedback
- Developer Tools
- AI Integration
---
