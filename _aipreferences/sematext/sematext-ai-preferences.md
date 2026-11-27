---
api_specs:
- filename: sematext-alert-notifications-api-openapi.yml
  format: yaml
  label: Sematext Alert Notifications API
  slug: sematext-alert-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sematext/openapi/sematext-alert-notifications-api-openapi.yml
- filename: sematext-alerts-api-openapi.yml
  format: yaml
  label: Sematext Alerts API
  slug: sematext-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sematext/openapi/sematext-alerts-api-openapi.yml
- filename: sematext-app-guests-api-openapi.yml
  format: yaml
  label: Sematext App guests API
  slug: sematext-app-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sematext/openapi/sematext-app-guests-api-openapi.yml
- filename: sematext-app-ips-api-openapi.yml
  format: yaml
  label: Sematext App IPs API
  slug: sematext-app-ips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sematext/openapi/sematext-app-ips-api-openapi.yml
- filename: sematext-app-tokens-api-openapi.yml
  format: yaml
  label: Sematext App tokens API
  slug: sematext-app-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sematext/openapi/sematext-app-tokens-api-openapi.yml
- filename: sematext-apps-api-openapi.yml
  format: yaml
  label: Sematext Apps API
  slug: sematext-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sematext/openapi/sematext-apps-api-openapi.yml
- filename: sematext-billing-api-openapi.yml
  format: yaml
  label: Sematext Billing API
  slug: sematext-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sematext/openapi/sematext-billing-api-openapi.yml
- filename: sematext-experience-app-api-openapi.yml
  format: yaml
  label: Sematext Experience App API
  slug: sematext-experience-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sematext/openapi/sematext-experience-app-api-openapi.yml
- filename: sematext-logs-app-api-openapi.yml
  format: yaml
  label: Sematext Logs App API
  slug: sematext-logs-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sematext/openapi/sematext-logs-app-api-openapi.yml
- filename: sematext-logs-app-usage-api-openapi.yml
  format: yaml
  label: Sematext Logs App usage API
  slug: sematext-logs-app-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sematext/openapi/sematext-logs-app-usage-api-openapi.yml
- filename: sematext-monitoring-app-api-openapi.yml
  format: yaml
  label: Sematext Monitoring App API
  slug: sematext-monitoring-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sematext/openapi/sematext-monitoring-app-api-openapi.yml
- filename: sematext-notifications-api-openapi.yml
  format: yaml
  label: Sematext Notifications API
  slug: sematext-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sematext/openapi/sematext-notifications-api-openapi.yml
- filename: sematext-reset-password-api-openapi.yml
  format: yaml
  label: Sematext Reset Password API
  slug: sematext-reset-password-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sematext/openapi/sematext-reset-password-api-openapi.yml
- filename: sematext-subscriptions-api-openapi.yml
  format: yaml
  label: Sematext Subscriptions API
  slug: sematext-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sematext/openapi/sematext-subscriptions-api-openapi.yml
- filename: sematext-tags-api-openapi.yml
  format: yaml
  label: Sematext Tags API
  slug: sematext-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sematext/openapi/sematext-tags-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access or search the Services through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other than tools that access or search the Services through the API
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
    llms_txt_url: https://sematext.com/llms.txt
    x-probed: https://sematext.com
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
name: Sematext
provenance_date: '2026-11-10'
provider_name: Sematext
provider_slug: sematext
slug: sematext-ai-preferences
source_date: '2026-11-10'
source_filename: sematext-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sematext.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sematext\naid: sematext\nurl: https://sematext.com/legal/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access or search the Services through the use of any engine, software, tool, agent, device or\n    mechanism (including spiders, robots, crawlers, data mining tools or the like) other than tools that access\n    or search the Services through the API\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://sematext.com/llms.txt\n  x-probed: https://sematext.com\n"
source_yaml_url: https://artifacts.apis.io/sematext/ai-preferences/sematext-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Sematext's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Observability
- Monitoring
- Logging
- Log Management
- Elasticsearch
- Tracing
- Synthetic Monitoring
- OpenTelemetry
---
