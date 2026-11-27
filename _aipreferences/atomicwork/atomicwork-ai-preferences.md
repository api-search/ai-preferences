---
api_specs:
- filename: atomicwork-assets-api-openapi.yml
  format: yaml
  label: Atomicwork Assets API
  slug: atomicwork-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-assets-api-openapi.yml
- filename: atomicwork-businesshourconfig-api-openapi.yml
  format: yaml
  label: Atomicwork Business Hour Config API
  slug: atomicwork-businesshourconfig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-businesshourconfig-api-openapi.yml
- filename: atomicwork-entities-api-openapi.yml
  format: yaml
  label: Atomicwork Entities API
  slug: atomicwork-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-entities-api-openapi.yml
- filename: atomicwork-forms-api-openapi.yml
  format: yaml
  label: Atomicwork Forms API
  slug: atomicwork-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-forms-api-openapi.yml
- filename: atomicwork-problems-api-openapi.yml
  format: yaml
  label: Atomicwork Problems API
  slug: atomicwork-problems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-problems-api-openapi.yml
- filename: atomicwork-requests-api-openapi.yml
  format: yaml
  label: Atomicwork Requests API
  slug: atomicwork-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-requests-api-openapi.yml
- filename: atomicwork-tags-api-openapi.yml
  format: yaml
  label: Atomicwork Tags API
  slug: atomicwork-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-tags-api-openapi.yml
- filename: atomicwork-users-api-openapi.yml
  format: yaml
  label: Atomicwork Users API
  slug: atomicwork-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-users-api-openapi.yml
- filename: atomicwork-workflows-api-openapi.yml
  format: yaml
  label: Atomicwork Workflows API
  slug: atomicwork-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-workflows-api-openapi.yml
- filename: atomicwork-workspaces-api-openapi.yml
  format: yaml
  label: Atomicwork Workspaces API
  slug: atomicwork-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-workspaces-api-openapi.yml
- filename: atomicwork-assignees-api-openapi.yml
  format: yaml
  label: Atomicwork Assignees API
  slug: atomicwork-assignees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-assignees-api-openapi.yml
- filename: atomicwork-importjobs-api-openapi.yml
  format: yaml
  label: Atomicwork Import Jobs API
  slug: atomicwork-importjobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-importjobs-api-openapi.yml
- filename: atomicwork-access-management-api-openapi.yml
  format: yaml
  label: Atomicwork Access Management API
  slug: atomicwork-access-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-access-management-api-openapi.yml
- filename: atomicwork-agent-groups-api-openapi.yml
  format: yaml
  label: Atomicwork Agent Groups API
  slug: atomicwork-agent-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-agent-groups-api-openapi.yml
- filename: atomicwork-audit-logs-api-openapi.yml
  format: yaml
  label: Atomicwork Audit Logs API
  slug: atomicwork-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-audit-logs-api-openapi.yml
- filename: atomicwork-change-management-api-openapi.yml
  format: yaml
  label: Atomicwork Change Management API
  slug: atomicwork-change-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-change-management-api-openapi.yml
- filename: atomicwork-custom-objects-api-openapi.yml
  format: yaml
  label: Atomicwork Custom Objects API
  slug: atomicwork-custom-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-custom-objects-api-openapi.yml
- filename: atomicwork-service-catalog-api-openapi.yml
  format: yaml
  label: Atomicwork Service Catalog API
  slug: atomicwork-service-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomicwork/openapi/atomicwork-service-catalog-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use manual or automated software, devices, scripts robots, other means or processes to “scrape”, “crawl” or “spider” any web pages contained in the Website;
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
    llms_txt_url: https://www.atomicwork.com/llms.txt
    x-probed: https://www.atomicwork.com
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
name: Atomicwork
provenance_date: '2026-11-09'
provider_name: Atomicwork
provider_slug: atomicwork
slug: atomicwork-ai-preferences
source_date: '2026-11-09'
source_filename: atomicwork-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.atomicwork.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Atomicwork\naid: atomicwork\nurl: https://www.atomicwork.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use manual or automated software, devices, scripts robots, other means or processes to “scrape”, “crawl”\n    or “spider” any web pages contained in the Website;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.atomicwork.com/llms.txt\n  x-probed: https://www.atomicwork.com\n"
source_yaml_url: https://artifacts.apis.io/atomicwork/ai-preferences/atomicwork-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Atomicwork's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Service Management
- ITSM
- ESM
- IT Service Desk
- Identity Governance
- Asset Management
- AI Agents
- MCP
- Enterprise
---
