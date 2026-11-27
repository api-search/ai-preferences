---
api_specs:
- filename: infranest-audit-log-api-openapi.yml
  format: yaml
  label: InfraNest Audit Log API
  slug: infranest-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-audit-log-api-openapi.yml
- filename: infranest-authentication-api-openapi.yml
  format: yaml
  label: InfraNest Authentication API
  slug: infranest-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-authentication-api-openapi.yml
- filename: infranest-automations-api-openapi.yml
  format: yaml
  label: InfraNest Automations API
  slug: infranest-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-automations-api-openapi.yml
- filename: infranest-billing-api-openapi.yml
  format: yaml
  label: InfraNest Billing API
  slug: infranest-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-billing-api-openapi.yml
- filename: infranest-certificates-api-openapi.yml
  format: yaml
  label: InfraNest Certificates API
  slug: infranest-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-certificates-api-openapi.yml
- filename: infranest-cloud-api-openapi.yml
  format: yaml
  label: InfraNest Cloud API
  slug: infranest-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-cloud-api-openapi.yml
- filename: infranest-cost-api-openapi.yml
  format: yaml
  label: InfraNest Cost API
  slug: infranest-cost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-cost-api-openapi.yml
- filename: infranest-cost-reporting-api-openapi.yml
  format: yaml
  label: InfraNest Cost reporting API
  slug: infranest-cost-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-cost-reporting-api-openapi.yml
- filename: infranest-custom-fields-api-openapi.yml
  format: yaml
  label: InfraNest Custom fields API
  slug: infranest-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-custom-fields-api-openapi.yml
- filename: infranest-dns-api-openapi.yml
  format: yaml
  label: InfraNest DNS API
  slug: infranest-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-dns-api-openapi.yml
- filename: infranest-domains-api-openapi.yml
  format: yaml
  label: InfraNest Domains API
  slug: infranest-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-domains-api-openapi.yml
- filename: infranest-drop-catch-api-openapi.yml
  format: yaml
  label: InfraNest Drop Catch API
  slug: infranest-drop-catch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-drop-catch-api-openapi.yml
- filename: infranest-dynamic-ip-api-openapi.yml
  format: yaml
  label: InfraNest Dynamic IP API
  slug: infranest-dynamic-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-dynamic-ip-api-openapi.yml
- filename: infranest-endpoints-api-openapi.yml
  format: yaml
  label: InfraNest Endpoints API
  slug: infranest-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-endpoints-api-openapi.yml
- filename: infranest-integration-logs-api-openapi.yml
  format: yaml
  label: InfraNest Integration Logs API
  slug: infranest-integration-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-integration-logs-api-openapi.yml
- filename: infranest-integrations-api-openapi.yml
  format: yaml
  label: InfraNest Integrations API
  slug: infranest-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-integrations-api-openapi.yml
- filename: infranest-monitoring-api-openapi.yml
  format: yaml
  label: InfraNest Monitoring API
  slug: infranest-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-monitoring-api-openapi.yml
- filename: infranest-organizations-api-openapi.yml
  format: yaml
  label: InfraNest Organizations API
  slug: infranest-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-organizations-api-openapi.yml
- filename: infranest-webhooks-api-openapi.yml
  format: yaml
  label: InfraNest Webhooks API
  slug: infranest-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Anything done with one of your tokens — by a script, a pipeline, an integration you built, a third-party tool or an AI assistant (for example through our MCP server) — is your instruction under § 4, whether or not a person reviewed it first.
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
    llms_txt_url: https://infranest.io/llms.txt
    x-probed: https://infranest.io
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
name: InfraNest
provenance_date: '2026-11-09'
provider_name: InfraNest
provider_slug: infranest
slug: infranest-ai-preferences
source_date: '2026-11-09'
source_filename: infranest-ai-preferences.yml
source_heading: AI Preferences
source_page: https://infranest.io/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: InfraNest\naid: infranest\nurl: https://infranest.io/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Anything done with one of your tokens — by a script, a pipeline, an integration you built, a third-party\n    tool or an AI assistant (for example through our MCP server) — is your instruction under § 4, whether or not\n    a person reviewed it first.\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://infranest.io/llms.txt\n  x-probed: https://infranest.io\n"
source_yaml_url: https://artifacts.apis.io/infranest/ai-preferences/infranest-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from InfraNest's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Infrastructure
- DNS
- Monitoring
- SSL
- Cloud
---
