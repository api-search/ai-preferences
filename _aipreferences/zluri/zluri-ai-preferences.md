---
api_specs:
- filename: zluri-data-upload-api-openapi.yml
  format: yaml
  label: Zluri Data Upload API
  slug: zluri-data-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zluri/openapi/zluri-data-upload-api-openapi.yml
- filename: zluri-instances-api-openapi.yml
  format: yaml
  label: Zluri Instances API
  slug: zluri-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zluri/openapi/zluri-instances-api-openapi.yml
- filename: zluri-syncs-api-openapi.yml
  format: yaml
  label: Zluri Syncs API
  slug: zluri-syncs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zluri/openapi/zluri-syncs-api-openapi.yml
- filename: zluri-webhooks-api-openapi.yml
  format: yaml
  label: Zluri Webhooks API
  slug: zluri-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zluri/openapi/zluri-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, scraper, deep-link, or other similar automated data gathering or extraction tools, program, algorithm, or methodology to access, acquire, copy or monitor this Website, either in whole or part;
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
    x-probed: https://www.zluri.com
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
name: Zluri
provenance_date: '2026-11-10'
provider_name: Zluri
provider_slug: zluri
slug: zluri-ai-preferences
source_date: '2026-11-10'
source_filename: zluri-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.zluri.com/policy/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zluri\naid: zluri\nurl: https://www.zluri.com/policy/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, scraper, deep-link, or other similar automated data gathering or extraction tools,\n    program, algorithm, or methodology to access, acquire, copy or monitor this Website, either in whole or part;\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.zluri.com\n"
source_yaml_url: https://artifacts.apis.io/zluri/ai-preferences/zluri-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Zluri's own page on 2026-11-10.
synthetic: false
tags:
- Identity and Access Management
- SaaS Management
---
