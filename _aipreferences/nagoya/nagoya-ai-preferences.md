---
api_specs:
- filename: nagoya-activities-api-openapi.yml
  format: yaml
  label: Nagoya University Activities API
  slug: nagoya-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-activities-api-openapi.yml
- filename: nagoya-client-prefixes-api-openapi.yml
  format: yaml
  label: Nagoya University Client Prefixes API
  slug: nagoya-client-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-client-prefixes-api-openapi.yml
- filename: nagoya-clients-api-openapi.yml
  format: yaml
  label: Nagoya University Clients API
  slug: nagoya-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-clients-api-openapi.yml
- filename: nagoya-credentials-api-openapi.yml
  format: yaml
  label: Nagoya University Credentials API
  slug: nagoya-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-credentials-api-openapi.yml
- filename: nagoya-doi-api-openapi.yml
  format: yaml
  label: Nagoya University Doi API
  slug: nagoya-doi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-doi-api-openapi.yml
- filename: nagoya-dois-api-openapi.yml
  format: yaml
  label: Nagoya University Dois API
  slug: nagoya-dois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-dois-api-openapi.yml
- filename: nagoya-events-api-openapi.yml
  format: yaml
  label: Nagoya University Events API
  slug: nagoya-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-events-api-openapi.yml
- filename: nagoya-heartbeat-api-openapi.yml
  format: yaml
  label: Nagoya University Heartbeat API
  slug: nagoya-heartbeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-heartbeat-api-openapi.yml
- filename: nagoya-media-api-openapi.yml
  format: yaml
  label: Nagoya University Media API
  slug: nagoya-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-media-api-openapi.yml
- filename: nagoya-metadata-api-openapi.yml
  format: yaml
  label: Nagoya University Metadata API
  slug: nagoya-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-metadata-api-openapi.yml
- filename: nagoya-prefixes-api-openapi.yml
  format: yaml
  label: Nagoya University Prefixes API
  slug: nagoya-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-prefixes-api-openapi.yml
- filename: nagoya-provider-prefixes-api-openapi.yml
  format: yaml
  label: Nagoya University Provider Prefixes API
  slug: nagoya-provider-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-provider-prefixes-api-openapi.yml
- filename: nagoya-providers-api-openapi.yml
  format: yaml
  label: Nagoya University Providers API
  slug: nagoya-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-providers-api-openapi.yml
- filename: nagoya-reports-api-openapi.yml
  format: yaml
  label: Nagoya University Reports API
  slug: nagoya-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-reports-api-openapi.yml
- filename: nagoya-repositories-api-openapi.yml
  format: yaml
  label: Nagoya University Repositories API
  slug: nagoya-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-repositories-api-openapi.yml
- filename: nagoya-usage-tracker-api-openapi.yml
  format: yaml
  label: Nagoya University Usage Tracker API
  slug: nagoya-usage-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-usage-tracker-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: 生成AIの利用が許可される場合には，透明性を担保するために，生成AIを利用したこと，生成AIの種類，利用した範囲や目的を明記することが原則求められます。
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://en.nagoya-u.ac.jp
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
name: Nagoya University
provenance_date: '2026-11-10'
provider_name: Nagoya University
provider_slug: nagoya
slug: nagoya-ai-preferences
source_date: '2026-11-10'
source_filename: nagoya-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nagoya-u.ac.jp/about-nu/declaration/ai/index.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nagoya University\naid: nagoya\nurl: https://www.nagoya-u.ac.jp/about-nu/declaration/ai/index.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 生成AIの利用が許可される場合には，透明性を担保するために，生成AIを利用したこと，生成AIの種類，利用した範囲や目的を明記することが原則求められます。\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://en.nagoya-u.ac.jp\n"
source_yaml_url: https://artifacts.apis.io/nagoya/ai-preferences/nagoya-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Nagoya University's own page on 2026-11-10.
synthetic: false
tags:
- Education
- Higher Education
- University
- Japan
- Designated National University
- Research
- Research Repository
- Open Access
- OAI-PMH
- Identity Federation
- Shibboleth
- Research Data
- Research Computing
---
