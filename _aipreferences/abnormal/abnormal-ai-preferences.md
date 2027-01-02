---
api_specs:
- filename: abnormal-ai-security-mailbox-formerly-known-as-abuse-mailbox-api-openapi.yml
  format: yaml
  label: Abnormal AI AI Security Mailbox (formerly known as Abuse Mailbox) API
  slug: abnormal-ai-security-mailbox-formerly-known-as-abuse-mailbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-ai-security-mailbox-formerly-known-as-abuse-mailbox-api-openapi.yml
- filename: abnormal-audit-logs-api-openapi.yml
  format: yaml
  label: Abnormal AI Audit Logs API
  slug: abnormal-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-audit-logs-api-openapi.yml
- filename: abnormal-cases-api-openapi.yml
  format: yaml
  label: Abnormal AI Cases API
  slug: abnormal-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-cases-api-openapi.yml
- filename: abnormal-dashboard-aggregations-api-openapi.yml
  format: yaml
  label: Abnormal AI Dashboard Aggregations API
  slug: abnormal-dashboard-aggregations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-dashboard-aggregations-api-openapi.yml
- filename: abnormal-detection360-api-openapi.yml
  format: yaml
  label: Abnormal AI Detection360 API
  slug: abnormal-detection360-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-detection360-api-openapi.yml
- filename: abnormal-employee-insights-api-openapi.yml
  format: yaml
  label: Abnormal AI Employee Insights API
  slug: abnormal-employee-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-employee-insights-api-openapi.yml
- filename: abnormal-messages-api-openapi.yml
  format: yaml
  label: Abnormal AI Messages API
  slug: abnormal-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-messages-api-openapi.yml
- filename: abnormal-resources-api-openapi.yml
  format: yaml
  label: Abnormal AI Resources API
  slug: abnormal-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-resources-api-openapi.yml
- filename: abnormal-roles-api-openapi.yml
  format: yaml
  label: Abnormal AI Roles API
  slug: abnormal-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-roles-api-openapi.yml
- filename: abnormal-search-and-respond-api-openapi.yml
  format: yaml
  label: Abnormal AI Search and Respond API
  slug: abnormal-search-and-respond-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-search-and-respond-api-openapi.yml
- filename: abnormal-security-settings-api-openapi.yml
  format: yaml
  label: Abnormal AI Security Settings API
  slug: abnormal-security-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-security-settings-api-openapi.yml
- filename: abnormal-spm-api-openapi.yml
  format: yaml
  label: Abnormal AI SPM API
  slug: abnormal-spm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-spm-api-openapi.yml
- filename: abnormal-threats-api-openapi.yml
  format: yaml
  label: Abnormal AI Threats API
  slug: abnormal-threats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-threats-api-openapi.yml
- filename: abnormal-tokens-api-openapi.yml
  format: yaml
  label: Abnormal AI Tokens API
  slug: abnormal-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-tokens-api-openapi.yml
- filename: abnormal-url-rewrite-api-openapi.yml
  format: yaml
  label: Abnormal AI URL Rewrite API
  slug: abnormal-url-rewrite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-url-rewrite-api-openapi.yml
- filename: abnormal-users-api-openapi.yml
  format: yaml
  label: Abnormal AI Users API
  slug: abnormal-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-users-api-openapi.yml
- filename: abnormal-vendors-api-openapi.yml
  format: yaml
  label: Abnormal AI Vendors API
  slug: abnormal-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-vendors-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated tool (e.g., robots, spiders) to use the Website or store, copy, modify, distribute, or resell any Website Content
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
    llms_txt_url: https://abnormal.ai/llms.txt
    x-probed: https://abnormal.ai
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
name: Abnormal AI
provenance_date: '2026-11-09'
provider_name: Abnormal AI
provider_slug: abnormal
slug: abnormal-ai-preferences
source_date: '2026-11-09'
source_filename: abnormal-ai-preferences.yml
source_heading: AI Preferences
source_page: https://abnormal.ai/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Abnormal AI\naid: abnormal\nurl: https://abnormal.ai/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated tool (e.g., robots, spiders) to use the Website or store, copy, modify, distribute, or\n    resell any Website Content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://abnormal.ai/llms.txt\n  x-probed: https://abnormal.ai\n"
source_yaml_url: https://artifacts.apis.io/abnormal/ai-preferences/abnormal-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Abnormal AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Security
- Email Security
- Cybersecurity
- Threat Intelligence
- Artificial Intelligence
- SOAR
- Identity
- Compliance
- Account Takeover
- Behavioral AI
- SaaS Security
- Phishing
- BEC
---
