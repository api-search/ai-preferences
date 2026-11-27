---
api_specs:
- filename: okteto-applications-api-openapi.yml
  format: yaml
  label: Okteto Applications API
  slug: okteto-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/okteto/openapi/okteto-applications-api-openapi.yml
- filename: okteto-namespaces-api-openapi.yml
  format: yaml
  label: Okteto Namespaces API
  slug: okteto-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/okteto/openapi/okteto-namespaces-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated services to circumvent the limits and quotas in our Services, such as account sharing, bulk account creation, or automatic request scheduling.
  agent_onboarding:
    stance: conditional
    text: Create accounts with automation or register accounts in bulk without prior written approval from Okteto.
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
    llms_txt_url: https://www.okteto.com/llms.txt
    x-probed: https://okteto.com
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
name: Okteto
provenance_date: '2026-11-10'
provider_name: Okteto
provider_slug: okteto
slug: okteto-ai-preferences
source_date: '2026-11-10'
source_filename: okteto-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.okteto.com/legal/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Okteto\naid: okteto\nurl: https://www.okteto.com/legal/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Create accounts with automation or register accounts in bulk without prior written approval from Okteto.\nagent_actions:\n  stance: prohibited\n  text: Use automated services to circumvent the limits and quotas in our Services, such as account sharing, bulk\n    account creation, or automatic request scheduling.\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.okteto.com/llms.txt\n  x-probed: https://okteto.com\n"
source_yaml_url: https://artifacts.apis.io/okteto/ai-preferences/okteto-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Okteto's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Kubernetes
- Developer Environments
- Cloud-Native
- Developer Tools
- Preview Environments
- AI Agents
- CLI
---
