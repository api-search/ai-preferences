---
api_specs:
- filename: doppel-alerts-api-openapi.yml
  format: yaml
  label: Doppel Alerts API
  slug: doppel-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-alerts-api-openapi.yml
- filename: doppel-brands-api-openapi.yml
  format: yaml
  label: Doppel Brands API
  slug: doppel-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-brands-api-openapi.yml
- filename: doppel-hrm-api-openapi.yml
  format: yaml
  label: Doppel Hrm API
  slug: doppel-hrm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-hrm-api-openapi.yml
- filename: doppel-phishing-simulation-api-openapi.yml
  format: yaml
  label: Doppel Phishing Simulation API
  slug: doppel-phishing-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-phishing-simulation-api-openapi.yml
- filename: doppel-protected-assets-api-openapi.yml
  format: yaml
  label: Doppel Protected Assets API
  slug: doppel-protected-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-protected-assets-api-openapi.yml
- filename: doppel-reports-api-openapi.yml
  format: yaml
  label: Doppel Reports API
  slug: doppel-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-reports-api-openapi.yml
- filename: doppel-scan-api-openapi.yml
  format: yaml
  label: Doppel Scan API
  slug: doppel-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-scan-api-openapi.yml
- filename: doppel-iocs-api-openapi.yml
  format: yaml
  label: Doppel Iocs API
  slug: doppel-iocs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-iocs-api-openapi.yml
- filename: doppel-reports-deprecated-api-openapi.yml
  format: yaml
  label: Doppel reports (deprecated) API
  slug: doppel-reports-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-reports-deprecated-api-openapi.yml
- filename: doppel-sms-responses-api-openapi.yml
  format: yaml
  label: Doppel Sms Responses API
  slug: doppel-sms-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-sms-responses-api-openapi.yml
- filename: doppel-urls-api-openapi.yml
  format: yaml
  label: Doppel URLS API
  slug: doppel-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-urls-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Site through automated or non-human means, whether through a bot, script or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Site.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.doppel.com/llms.txt
    x-probed: https://www.doppel.com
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
name: Doppel
provenance_date: '2026-11-09'
provider_name: Doppel
provider_slug: doppel
slug: doppel-ai-preferences
source_date: '2026-11-09'
source_filename: doppel-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.doppel.com/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Doppel\naid: doppel\nurl: https://www.doppel.com/legal/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: you will not access the Site through automated or non-human means, whether through a bot, script or otherwise\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing\
  \ agent to make purchases on the Site.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.doppel.com/llms.txt\n  x-probed: https://www.doppel.com\n"
source_yaml_url: https://artifacts.apis.io/doppel/ai-preferences/doppel-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Doppel's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Security
- Cybersecurity
- Digital Risk Protection
- Social Engineering Defense
- Brand Protection
- Anti-Phishing
- Threat Intelligence
- Human Risk Management
- Takedowns
- Artificial Intelligence
- Social-Engineering
- Defense
---
