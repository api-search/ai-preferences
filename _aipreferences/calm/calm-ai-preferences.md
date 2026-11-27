---
api_specs:
- filename: calm-authentication-api-openapi.yml
  format: yaml
  label: Calm Authentication API
  slug: calm-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calm/openapi/calm-authentication-api-openapi.yml
- filename: calm-subscriptions-api-openapi.yml
  format: yaml
  label: Calm Subscriptions API
  slug: calm-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calm/openapi/calm-subscriptions-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Develop or use any applications that interact with the Services without our prior written consent;
  agent_onboarding:
    stance: conditional
    text: You agree not to create an account if we have previously removed you or your account from any of the Services, unless we expressly agree otherwise.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: By accessing or using such AI Features, you acknowledge and agree that Calm and its third-party service providers may process any User Content, and any other information, prompts, queries, inputs or materials submitted by you to the AI Features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.calm.com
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
name: Calm
provenance_date: '2026-11-09'
provider_name: Calm
provider_slug: calm
slug: calm-ai-preferences
source_date: '2026-11-09'
source_filename: calm-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.calm.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Calm\naid: calm\nurl: https://www.calm.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: By accessing or using such AI Features, you acknowledge and agree that Calm and its third-party service\n    providers may process any User Content, and any other information, prompts, queries, inputs or materials submitted\n    by you to the AI Features\nagent_onboarding:\n  stance: conditional\n  text: You agree not to create an account if we have previously removed you or your account\
  \ from any of the Services,\n    unless we expressly agree otherwise.\nagent_actions:\n  stance: prohibited\n  text: Develop or use any applications that interact with the Services without our prior written consent;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.calm.com\n"
source_yaml_url: https://artifacts.apis.io/calm/ai-preferences/calm-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Calm's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Mental Health
- Wellness
- Meditation
- Mindfulness
- Sleep
- Employee Benefits
- Health
- B2B
- Subscription
---
