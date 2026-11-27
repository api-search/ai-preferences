---
api_specs:
- filename: localclarity-endpoints-api-openapi.yml
  format: yaml
  label: LocalClarity Endpoints API
  slug: localclarity-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localclarity/openapi/localclarity-endpoints-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You will not (i) use or launch any automated system, including, “robots,” “spiders,” or “offline readers,” that sends more request messages to our servers in a given period of time than a human can reasonably produce in the same period by using a conventional browser;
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
    x-probed: https://www.localclarity.com
  train_ai:
    stance: prohibited
    text: We will use Customer Data only in order to provide the Subscription Service and Consulting Service to you and only as permitted by applicable law, this Agreement, and our Privacy Policy, located on the Website.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: LocalClarity
provenance_date: '2026-11-09'
provider_name: LocalClarity
provider_slug: localclarity
slug: localclarity-ai-preferences
source_date: '2026-11-09'
source_filename: localclarity-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.localclarity.com/terms/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LocalClarity\naid: localclarity\nurl: https://www.localclarity.com/terms/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We will use Customer Data only in order to provide the Subscription Service and Consulting Service to you\n    and only as permitted by applicable law, this Agreement, and our Privacy Policy, located on the Website.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You will not (i) use or launch any automated system,\
  \ including, “robots,” “spiders,” or “offline readers,”\n    that sends more request messages to our servers in a given period of time than a human can reasonably produce\n    in the same period by using a conventional browser;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.localclarity.com\n"
source_yaml_url: https://artifacts.apis.io/localclarity/ai-preferences/localclarity-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from LocalClarity's own page on 2026-11-09.
synthetic: false
tags:
- Local SEO
- Google Business Profile
- Review Management
- Local Search
- Listings Management
- Reputation Management
- Local Marketing
- Business Listings
- Location Data
- Sentiment Analysis
- Multi-Location Brands
- Marketing
---
