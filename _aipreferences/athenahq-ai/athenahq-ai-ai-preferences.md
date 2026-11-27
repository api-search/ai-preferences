---
api_specs:
- filename: athenahq-ai-ai-access-api-openapi.yml
  format: yaml
  label: AthenaHQ AI Access API
  slug: athenahq-ai-ai-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-ai-access-api-openapi.yml
- filename: athenahq-ai-ai-search-value-api-openapi.yml
  format: yaml
  label: AthenaHQ AI Search Value API
  slug: athenahq-ai-ai-search-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-ai-search-value-api-openapi.yml
- filename: athenahq-ai-analytics-api-openapi.yml
  format: yaml
  label: AthenaHQ Analytics API
  slug: athenahq-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-analytics-api-openapi.yml
- filename: athenahq-ai-attributes-api-openapi.yml
  format: yaml
  label: AthenaHQ Attributes API
  slug: athenahq-ai-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-attributes-api-openapi.yml
- filename: athenahq-ai-basics-api-openapi.yml
  format: yaml
  label: AthenaHQ Basics API
  slug: athenahq-ai-basics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-basics-api-openapi.yml
- filename: athenahq-ai-billing-api-openapi.yml
  format: yaml
  label: AthenaHQ Billing API
  slug: athenahq-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-billing-api-openapi.yml
- filename: athenahq-ai-content-api-openapi.yml
  format: yaml
  label: AthenaHQ Content API
  slug: athenahq-ai-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-content-api-openapi.yml
- filename: athenahq-ai-groups-api-openapi.yml
  format: yaml
  label: AthenaHQ Groups API
  slug: athenahq-ai-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-groups-api-openapi.yml
- filename: athenahq-ai-knowledge-base-api-openapi.yml
  format: yaml
  label: AthenaHQ Knowledge Base API
  slug: athenahq-ai-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-knowledge-base-api-openapi.yml
- filename: athenahq-ai-metrics-api-openapi.yml
  format: yaml
  label: AthenaHQ Metrics API
  slug: athenahq-ai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-metrics-api-openapi.yml
- filename: athenahq-ai-pitch-workspace-api-openapi.yml
  format: yaml
  label: AthenaHQ Pitch Workspace API
  slug: athenahq-ai-pitch-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-pitch-workspace-api-openapi.yml
- filename: athenahq-ai-seo-recommendations-api-openapi.yml
  format: yaml
  label: AthenaHQ SEO Recommendations API
  slug: athenahq-ai-seo-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-seo-recommendations-api-openapi.yml
- filename: athenahq-ai-sources-api-openapi.yml
  format: yaml
  label: AthenaHQ Sources API
  slug: athenahq-ai-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-sources-api-openapi.yml
- filename: athenahq-ai-team-management-api-openapi.yml
  format: yaml
  label: AthenaHQ Team Management API
  slug: athenahq-ai-team-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-team-management-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated means to scrape or extract non-public portions of the Services except through an AthenaHQ-provided API or with our written permission.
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
    llms_txt_url: https://athenahq.ai/llms.txt
    x-probed: https://athenahq.ai
  train_ai:
    stance: conditional
    text: Use non-public portions of the Services to build, train, market, or operate a product or service that competes with AthenaHQ.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AthenaHQ
provenance_date: '2026-11-09'
provider_name: AthenaHQ
provider_slug: athenahq-ai
slug: athenahq-ai-ai-preferences
source_date: '2026-11-09'
source_filename: athenahq-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://athenahq.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AthenaHQ\naid: athenahq-ai\nurl: https://athenahq.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use non-public portions of the Services to build, train, market, or operate a product or service that competes\n    with AthenaHQ.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated means to scrape or extract non-public portions of the Services except through an AthenaHQ-provided\n    API or with our written permission.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://athenahq.ai/llms.txt\n  x-probed: https://athenahq.ai\n"
source_yaml_url: https://artifacts.apis.io/athenahq-ai/ai-preferences/athenahq-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from AthenaHQ's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Marketing
- Search
- Platform
- Enterprise
---
