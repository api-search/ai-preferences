---
api_specs:
- filename: saas-alerts-events-api-openapi.yml
  format: yaml
  label: SaaS Alerts Events API
  slug: saas-alerts-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saas-alerts/openapi/saas-alerts-events-api-openapi.yml
- filename: saas-alerts-reports-api-openapi.yml
  format: yaml
  label: SaaS Alerts Reports API
  slug: saas-alerts-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saas-alerts/openapi/saas-alerts-reports-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Using bots, individuals, or any kind of automated or manual process to copy, download, or hot-link the Websites.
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
    x-probed: https://www.saasalerts.com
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
name: SaaS Alerts
provenance_date: '2026-11-10'
provider_name: SaaS Alerts
provider_slug: saas-alerts
slug: saas-alerts-ai-preferences
source_date: '2026-11-10'
source_filename: saas-alerts-ai-preferences.yml
source_heading: AI Preferences
source_page: https://saasalerts.com/terms-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SaaS Alerts\naid: saas-alerts\nurl: https://saasalerts.com/terms-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Using bots, individuals, or any kind of automated or manual process to copy, download, or hot-link the Websites.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://www.saasalerts.com\n"
source_yaml_url: https://artifacts.apis.io/saas-alerts/ai-preferences/saas-alerts-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from SaaS Alerts's own page on 2026-11-10.
synthetic: false
tags:
- MSP
- SaaS Security
- Security Monitoring
- Threat Detection
- Microsoft 365
- Google Workspace
- MSSP
---
