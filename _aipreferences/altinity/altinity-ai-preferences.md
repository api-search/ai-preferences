---
api_specs:
- filename: altinity-auth-api-openapi.yml
  format: yaml
  label: Altinity Auth API
  slug: altinity-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altinity/openapi/altinity-auth-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Customer may not conduct any security testing of Altinity or the Service, including but not limited to, penetration testing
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
    llms_txt_url: https://altinity.com/llms.txt
    x-probed: https://altinity.com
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
name: Altinity
provenance_date: '2026-11-09'
provider_name: Altinity
provider_slug: altinity
slug: altinity-ai-preferences
source_date: '2026-11-09'
source_filename: altinity-ai-preferences.yml
source_heading: AI Preferences
source_page: https://altinity.com/wp-content/uploads/2022/09/Altinity.Cloud-Terms-of-Service.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Altinity\naid: altinity\nurl: https://altinity.com/wp-content/uploads/2022/09/Altinity.Cloud-Terms-of-Service.pdf\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Customer may not conduct any security testing of Altinity or the Service, including but not limited to,\n    penetration testing\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://altinity.com/llms.txt\n  x-probed: https://altinity.com\n"
source_yaml_url: https://artifacts.apis.io/altinity/ai-preferences/altinity-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Altinity's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Big Data
- ClickHouse
- Analytics
- Database
- Managed Cloud
- Kubernetes
- Real-Time Analytics
- Open Source
---
