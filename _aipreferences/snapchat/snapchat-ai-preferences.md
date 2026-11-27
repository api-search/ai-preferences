---
api_specs:
- filename: snapchat-conversion-events-api-openapi.yml
  format: yaml
  label: Snapchat Conversion Events API
  slug: snapchat-conversion-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapchat/openapi/snapchat-conversion-events-api-openapi.yml
- filename: snapchat-user-profile-api-openapi.yml
  format: yaml
  label: Snapchat User Profile API
  slug: snapchat-user-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapchat/openapi/snapchat-user-profile-api-openapi.yml
- filename: snapchat-oauth-api-openapi.yml
  format: yaml
  label: Snapchat O Auth API
  slug: snapchat-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapchat/openapi/snapchat-oauth-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, crawler, scraper, script, software, or other automated or semi-automated means
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Our Services include AI-enabled features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://snap.com
  train_ai:
    stance: prohibited
    text: use or share Outputs that will be used to train, develop, or fine tune models, services, or other AI technologies
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Snapchat
provenance_date: '2026-11-10'
provider_name: Snapchat
provider_slug: snapchat
slug: snapchat-ai-preferences
source_date: '2026-11-10'
source_filename: snapchat-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.snap.com/terms?lang=en-US
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Snapchat\naid: snapchat\nurl: https://www.snap.com/terms?lang=en-US\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use or share Outputs that will be used to train, develop, or fine tune models, services, or other AI technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Our Services include AI-enabled features\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, crawler, scraper, script, software, or other automated or semi-automated means\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://snap.com\n"
source_yaml_url: https://artifacts.apis.io/snapchat/ai-preferences/snapchat-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Snapchat's own page on 2026-11-10.
synthetic: false
tags:
- Advertising
- Augmented Reality
- Marketing
- Messaging
- Social Media
---
