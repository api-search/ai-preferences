---
api_specs:
- filename: santosautomation-com-agent-readiness-api-openapi.yml
  format: yaml
  label: santosautomation-com Agent Readiness API
  slug: santosautomation-com-agent-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-agent-readiness-api-openapi.yml
- filename: santosautomation-com-content-extraction-api-openapi.yml
  format: yaml
  label: santosautomation-com Content Extraction API
  slug: santosautomation-com-content-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-content-extraction-api-openapi.yml
- filename: santosautomation-com-deep-page-audit-api-openapi.yml
  format: yaml
  label: santosautomation-com Deep Page Audit API
  slug: santosautomation-com-deep-page-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-deep-page-audit-api-openapi.yml
- filename: santosautomation-com-deep-website-intelligence-api-openapi.yml
  format: yaml
  label: santosautomation-com Deep Website Intelligence API
  slug: santosautomation-com-deep-website-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-deep-website-intelligence-api-openapi.yml
- filename: santosautomation-com-feed-parser-api-openapi.yml
  format: yaml
  label: santosautomation-com Feed Parser API
  slug: santosautomation-com-feed-parser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-feed-parser-api-openapi.yml
- filename: santosautomation-com-free-tools-api-openapi.yml
  format: yaml
  label: santosautomation-com Free Tools API
  slug: santosautomation-com-free-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-free-tools-api-openapi.yml
- filename: santosautomation-com-link-map-api-openapi.yml
  format: yaml
  label: santosautomation-com Link Map API
  slug: santosautomation-com-link-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-link-map-api-openapi.yml
- filename: santosautomation-com-quick-intelligence-api-openapi.yml
  format: yaml
  label: santosautomation-com Quick Intelligence API
  slug: santosautomation-com-quick-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-quick-intelligence-api-openapi.yml
- filename: santosautomation-com-safe-fetch-api-openapi.yml
  format: yaml
  label: santosautomation-com Safe Fetch API
  slug: santosautomation-com-safe-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-safe-fetch-api-openapi.yml
- filename: santosautomation-com-screenshot-pdf-render-api-openapi.yml
  format: yaml
  label: santosautomation-com Screenshot & PDF Render API
  slug: santosautomation-com-screenshot-pdf-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-screenshot-pdf-render-api-openapi.yml
- filename: santosautomation-com-structured-extraction-api-openapi.yml
  format: yaml
  label: santosautomation-com Structured Extraction API
  slug: santosautomation-com-structured-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-structured-extraction-api-openapi.yml
- filename: santosautomation-com-summarizer-api-openapi.yml
  format: yaml
  label: santosautomation-com Summarizer API
  slug: santosautomation-com-summarizer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santosautomation-com/openapi/santosautomation-com-summarizer-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Agent Readiness never authenticates to or pays the audited target, creates target accounts, submits forms, or invokes target business tools.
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
    llms_txt_url: https://santosautomation.com/llms.txt
    x-probed: https://santosautomation.com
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
name: santosautomation-com
provenance_date: '2026-11-10'
provider_name: santosautomation-com
provider_slug: santosautomation-com
slug: santosautomation-com-ai-preferences
source_date: '2026-11-10'
source_filename: santosautomation-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.santosautomation.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: santosautomation-com\naid: santosautomation-com\nurl: https://www.santosautomation.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Agent Readiness never authenticates to or pays the audited target, creates target accounts, submits forms,\n    or invokes target business tools.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://santosautomation.com/llms.txt\n  x-probed: https://santosautomation.com\n"
source_yaml_url: https://artifacts.apis.io/santosautomation-com/ai-preferences/santosautomation-com-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from santosautomation-com's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Automation
- Website Intelligence
- Agent Readiness
- OpenAPI
- Security
---
