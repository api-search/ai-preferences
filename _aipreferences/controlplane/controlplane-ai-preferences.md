---
api_specs:
- filename: controlplane-about-api-openapi.yml
  format: yaml
  label: ControlPlane About API
  slug: controlplane-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-about-api-openapi.yml
- filename: controlplane-artifacts-api-openapi.yml
  format: yaml
  label: ControlPlane Artifacts API
  slug: controlplane-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-artifacts-api-openapi.yml
- filename: controlplane-audit-api-openapi.yml
  format: yaml
  label: ControlPlane Audit API
  slug: controlplane-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-audit-api-openapi.yml
- filename: controlplane-controlplane-api-api-openapi.yml
  format: yaml
  label: ControlPlane ControlPlane API
  slug: controlplane-controlplane-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-controlplane-api-api-openapi.yml
- filename: controlplane-docker-api-openapi.yml
  format: yaml
  label: ControlPlane Docker API
  slug: controlplane-docker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-docker-api-openapi.yml
- filename: controlplane-health-api-openapi.yml
  format: yaml
  label: ControlPlane Health API
  slug: controlplane-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-health-api-openapi.yml
- filename: controlplane-helm-api-openapi.yml
  format: yaml
  label: ControlPlane Helm API
  slug: controlplane-helm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-helm-api-openapi.yml
- filename: controlplane-org-api-openapi.yml
  format: yaml
  label: ControlPlane Org API
  slug: controlplane-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-org-api-openapi.yml
- filename: controlplane-quota-catalog-api-openapi.yml
  format: yaml
  label: ControlPlane Quota Catalog API
  slug: controlplane-quota-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-quota-catalog-api-openapi.yml
- filename: controlplane-quota-increase-requests-api-openapi.yml
  format: yaml
  label: ControlPlane Quota Increase Requests API
  slug: controlplane-quota-increase-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-quota-increase-requests-api-openapi.yml
- filename: controlplane-resources-api-openapi.yml
  format: yaml
  label: ControlPlane Resources API
  slug: controlplane-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-resources-api-openapi.yml
- filename: controlplane-signups-api-openapi.yml
  format: yaml
  label: ControlPlane Signups API
  slug: controlplane-signups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-signups-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Actions taken through APIs, software agents, Model Context Protocol tools, or other automated systems using Your credentials, permissions, or authorized connections will be treated as actions taken by You.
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
    llms_txt_url: https://controlplane.com/llms.txt
    x-probed: https://controlplane.com
  train_ai:
    stance: prohibited
    text: Your container images are accessible to Control Plane. They are only used by Control Plane to run your workloads and not for any other purpose.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ControlPlane
provenance_date: '2026-11-09'
provider_name: ControlPlane
provider_slug: controlplane
slug: controlplane-ai-preferences
source_date: '2026-11-09'
source_filename: controlplane-ai-preferences.yml
source_heading: AI Preferences
source_page: https://controlplane.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ControlPlane\naid: controlplane\nurl: https://controlplane.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Your container images are accessible to Control Plane. They are only used by Control Plane to run your workloads\n    and not for any other purpose.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Actions taken through APIs, software agents, Model Context Protocol tools, or other automated systems using\n    Your credentials,\
  \ permissions, or authorized connections will be treated as actions taken by You.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://controlplane.com/llms.txt\n  x-probed: https://controlplane.com\n"
source_yaml_url: https://artifacts.apis.io/controlplane/ai-preferences/controlplane-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from ControlPlane's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cloud
- Virtualization
- Artificial Intelligence
- DevOps
---
