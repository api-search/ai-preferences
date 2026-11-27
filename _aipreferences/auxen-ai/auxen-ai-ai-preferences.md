---
api_specs:
- filename: auxen-ai-billing-api-openapi.yml
  format: yaml
  label: Auxen Billing API
  slug: auxen-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-billing-api-openapi.yml
- filename: auxen-ai-deployments-api-openapi.yml
  format: yaml
  label: Auxen Deployments API
  slug: auxen-ai-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-deployments-api-openapi.yml
- filename: auxen-ai-deprecated-api-openapi.yml
  format: yaml
  label: Auxen Deprecated API
  slug: auxen-ai-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-deprecated-api-openapi.yml
- filename: auxen-ai-inference-api-openapi.yml
  format: yaml
  label: Auxen Inference API
  slug: auxen-ai-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-inference-api-openapi.yml
- filename: auxen-ai-models-api-openapi.yml
  format: yaml
  label: Auxen Models API
  slug: auxen-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-models-api-openapi.yml
- filename: auxen-ai-pay-with-usdc-api-openapi.yml
  format: yaml
  label: Auxen Pay with USDC API
  slug: auxen-ai-pay-with-usdc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-pay-with-usdc-api-openapi.yml
- filename: auxen-ai-scheduling-api-openapi.yml
  format: yaml
  label: Auxen Scheduling API
  slug: auxen-ai-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-scheduling-api-openapi.yml
- filename: auxen-ai-webhooks-api-openapi.yml
  format: yaml
  label: Auxen Webhooks API
  slug: auxen-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-webhooks-api-openapi.yml
- filename: auxen-ai-workers-api-openapi.yml
  format: yaml
  label: Auxen Workers API
  slug: auxen-ai-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auxen-ai/openapi/auxen-ai-workers-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Read websites against their terms, get past logins, paywalls or access controls, or put heavy load on a site.
  agent_onboarding:
    stance: conditional
    text: If you pay with USDC without an account, your first payment creates an account linked to the paying wallet
  agent_purchases:
    stance: conditional
    text: for any software that authorizes them for you, such as an AI agent.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://auxen.ai/llms.txt
    x-probed: https://auxen.ai
  train_ai:
    stance: prohibited
    text: We do not train models on Customer Content.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Auxen
provenance_date: '2026-11-09'
provider_name: Auxen
provider_slug: auxen-ai
slug: auxen-ai-ai-preferences
source_date: '2026-11-09'
source_filename: auxen-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://auxen.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Auxen\naid: auxen-ai\nurl: https://auxen.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not train models on Customer Content.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: If you pay with USDC without an account, your first payment creates an account linked to the paying wallet\nagent_actions:\n  stance: prohibited\n  text: Read websites against their terms, get past logins, paywalls or access controls, or put heavy load on a\n    site.\nagent_purchases:\n  stance: conditional\n\
  \  text: for any software that authorizes them for you, such as an AI agent.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://auxen.ai/llms.txt\n  x-probed: https://auxen.ai\n"
source_yaml_url: https://artifacts.apis.io/auxen-ai/ai-preferences/auxen-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Auxen's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Automation
- Platform
- Workers
- Productivity
---
