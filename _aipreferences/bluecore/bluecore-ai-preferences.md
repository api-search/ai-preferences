---
api_specs:
- filename: bluecore-authn-api-openapi.yml
  format: yaml
  label: Bluecore Authn API
  slug: bluecore-authn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecore/openapi/bluecore-authn-api-openapi.yml
- filename: bluecore-campaignsapipublic-api-openapi.yml
  format: yaml
  label: Bluecore CampaignsAPIPublic API
  slug: bluecore-campaignsapipublic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecore/openapi/bluecore-campaignsapipublic-api-openapi.yml
- filename: bluecore-direct-send-api-openapi.yml
  format: yaml
  label: Bluecore Direct send API
  slug: bluecore-direct-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecore/openapi/bluecore-direct-send-api-openapi.yml
- filename: bluecore-eligibility-api-openapi.yml
  format: yaml
  label: Bluecore Eligibility API
  slug: bluecore-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecore/openapi/bluecore-eligibility-api-openapi.yml
- filename: bluecore-profile-api-openapi.yml
  format: yaml
  label: Bluecore Profile API
  slug: bluecore-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecore/openapi/bluecore-profile-api-openapi.yml
- filename: bluecore-transactional-api-openapi.yml
  format: yaml
  label: Bluecore Transactional API
  slug: bluecore-transactional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecore/openapi/bluecore-transactional-api-openapi.yml
- filename: bluecore-get-status-api-openapi.yml
  format: yaml
  label: Bluecore GET STATUS API
  slug: bluecore-get-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecore/openapi/bluecore-get-status-api-openapi.yml
- filename: bluecore-send-email-api-openapi.yml
  format: yaml
  label: Bluecore SEND EMAIL API
  slug: bluecore-send-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluecore/openapi/bluecore-send-email-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: introduce software or automated agents or scripts to the Site so as to produce multiple accounts, generate automated searches, requests and queries, or to strip, scrape, or mine data from the Site.
  agent_onboarding:
    stance: prohibited
    text: introduce software or automated agents or scripts to the Site so as to produce multiple accounts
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
    llms_txt_url: https://www.bluecore.com/llms.txt
    x-probed: https://bluecore.com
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
name: Bluecore
provenance_date: '2026-11-09'
provider_name: Bluecore
provider_slug: bluecore
slug: bluecore-ai-preferences
source_date: '2026-11-09'
source_filename: bluecore-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bluecore.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bluecore\naid: bluecore\nurl: https://www.bluecore.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: introduce software or automated agents or scripts to the Site so as to produce multiple accounts\nagent_actions:\n  stance: prohibited\n  text: introduce software or automated agents or scripts to the Site so as to produce multiple accounts, generate\n    automated searches, requests and queries, or to strip, scrape, or mine data\
  \ from the Site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.bluecore.com/llms.txt\n  x-probed: https://bluecore.com\n"
source_yaml_url: https://artifacts.apis.io/bluecore/ai-preferences/bluecore-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Bluecore's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Retail
- Marketing
- Customer Data Platform
- Personalization
- Email
- SMS
- Messaging
- E-Commerce
- Consent
---
