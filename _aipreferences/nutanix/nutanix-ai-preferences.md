---
api_specs:
- filename: nutanix-alerts-api-openapi.yml
  format: yaml
  label: Nutanix Alerts API
  slug: nutanix-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-alerts-api-openapi.yml
- filename: nutanix-categories-api-openapi.yml
  format: yaml
  label: Nutanix Categories API
  slug: nutanix-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-categories-api-openapi.yml
- filename: nutanix-clusters-api-openapi.yml
  format: yaml
  label: Nutanix Clusters API
  slug: nutanix-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-clusters-api-openapi.yml
- filename: nutanix-hosts-api-openapi.yml
  format: yaml
  label: Nutanix Hosts API
  slug: nutanix-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-hosts-api-openapi.yml
- filename: nutanix-images-api-openapi.yml
  format: yaml
  label: Nutanix Images API
  slug: nutanix-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-images-api-openapi.yml
- filename: nutanix-network-security-rules-api-openapi.yml
  format: yaml
  label: Nutanix Network Security Rules API
  slug: nutanix-network-security-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-network-security-rules-api-openapi.yml
- filename: nutanix-projects-api-openapi.yml
  format: yaml
  label: Nutanix Projects API
  slug: nutanix-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-projects-api-openapi.yml
- filename: nutanix-protection-domains-api-openapi.yml
  format: yaml
  label: Nutanix Protection Domains API
  slug: nutanix-protection-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-protection-domains-api-openapi.yml
- filename: nutanix-snapshots-api-openapi.yml
  format: yaml
  label: Nutanix Snapshots API
  slug: nutanix-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-snapshots-api-openapi.yml
- filename: nutanix-storage-containers-api-openapi.yml
  format: yaml
  label: Nutanix Storage Containers API
  slug: nutanix-storage-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-storage-containers-api-openapi.yml
- filename: nutanix-storage-pools-api-openapi.yml
  format: yaml
  label: Nutanix Storage Pools API
  slug: nutanix-storage-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-storage-pools-api-openapi.yml
- filename: nutanix-subnets-api-openapi.yml
  format: yaml
  label: Nutanix Subnets API
  slug: nutanix-subnets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-subnets-api-openapi.yml
- filename: nutanix-virtual-disks-api-openapi.yml
  format: yaml
  label: Nutanix Virtual Disks API
  slug: nutanix-virtual-disks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-virtual-disks-api-openapi.yml
- filename: nutanix-webhooks-api-openapi.yml
  format: yaml
  label: Nutanix Webhooks API
  slug: nutanix-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-webhooks-api-openapi.yml
- filename: nutanix-vms-api-openapi.yml
  format: yaml
  label: Nutanix V Ms API
  slug: nutanix-vms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-vms-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, scraper, or other automated means to access the Sites or any accounts, computer systems, software, infrastructure, or networks of Nutanix or any third party without Nutanix’s express written permission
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
    x-probed: https://www.nutanix.com
  train_ai:
    stance: prohibited
    text: Extract, scrape, or harvest AI Output for purposes of building, benchmarking, or training another AI system, product, or service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Nutanix
provenance_date: '2026-11-10'
provider_name: Nutanix
provider_slug: nutanix
slug: nutanix-ai-preferences
source_date: '2026-11-10'
source_filename: nutanix-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nutanix.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nutanix\naid: nutanix\nurl: https://www.nutanix.com/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Extract, scrape, or harvest AI Output for purposes of building, benchmarking, or training another AI system,\n    product, or service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, scraper, or other automated means to access the Sites or any accounts, computer systems,\n    software, infrastructure,\
  \ or networks of Nutanix or any third party without Nutanix’s express written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.nutanix.com\n"
source_yaml_url: https://artifacts.apis.io/nutanix/ai-preferences/nutanix-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Nutanix's own page on 2026-11-10.
synthetic: false
tags:
- Cloud Management
- Hyperconverged
- Infrastructure
- Virtualization
- Kubernetes
- Database
- Data Center
---
