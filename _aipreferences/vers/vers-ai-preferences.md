---
api_specs:
- filename: vers-commit-tags-api-openapi.yml
  format: yaml
  label: Vers Commit Tags API
  slug: vers-commit-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-commit-tags-api-openapi.yml
- filename: vers-commits-api-openapi.yml
  format: yaml
  label: Vers Commits API
  slug: vers-commits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-commits-api-openapi.yml
- filename: vers-deploy-api-openapi.yml
  format: yaml
  label: Vers Deploy API
  slug: vers-deploy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-deploy-api-openapi.yml
- filename: vers-domains-api-openapi.yml
  format: yaml
  label: Vers Domains API
  slug: vers-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-domains-api-openapi.yml
- filename: vers-env-vars-api-openapi.yml
  format: yaml
  label: Vers Env Vars API
  slug: vers-env-vars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-env-vars-api-openapi.yml
- filename: vers-images-api-openapi.yml
  format: yaml
  label: Vers Images API
  slug: vers-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-images-api-openapi.yml
- filename: vers-keys-api-openapi.yml
  format: yaml
  label: Vers Keys API
  slug: vers-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-keys-api-openapi.yml
- filename: vers-public-repositories-api-openapi.yml
  format: yaml
  label: Vers Public Repositories API
  slug: vers-public-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-public-repositories-api-openapi.yml
- filename: vers-repositories-api-openapi.yml
  format: yaml
  label: Vers Repositories API
  slug: vers-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-repositories-api-openapi.yml
- filename: vers-system-api-openapi.yml
  format: yaml
  label: Vers System API
  slug: vers-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-system-api-openapi.yml
- filename: vers-vm-api-openapi.yml
  format: yaml
  label: Vers Vm API
  slug: vers-vm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-vm-api-openapi.yml
- filename: vers-vms-api-openapi.yml
  format: yaml
  label: Vers Vms API
  slug: vers-vms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-vms-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Users who deploy AI agents (whether headless or otherwise) via shell authentication or other programmatic means are the principal and bear full legal responsibility for all actions taken by those agents on the Service.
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
    llms_txt_url: https://vers.sh/llms.txt
    x-probed: https://vers.sh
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
name: Vers
provenance_date: '2026-11-10'
provider_name: Vers
provider_slug: vers
slug: vers-ai-preferences
source_date: '2026-11-10'
source_filename: vers-ai-preferences.yml
source_heading: AI Preferences
source_page: https://vers.sh/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vers\naid: vers\nurl: https://vers.sh/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Users who deploy AI agents (whether headless or otherwise) via shell authentication or other programmatic\n    means are the principal and bear full legal responsibility for all actions taken by those agents on the Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://vers.sh/llms.txt\n  x-probed: https://vers.sh\n"
source_yaml_url: https://artifacts.apis.io/vers/ai-preferences/vers-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Vers's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Compute
- Virtualization
- MicroVM
- Orchestration
- Infrastructure
- AI Agents
- Developer Tools
- Sandbox
- CI/CD
---
