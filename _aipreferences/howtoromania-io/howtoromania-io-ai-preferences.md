---
api_specs:
- filename: howtoromania-io-billing-api-openapi.yml
  format: yaml
  label: HowToRomania Billing API
  slug: howtoromania-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-billing-api-openapi.yml
- filename: howtoromania-io-bnr-rates-free-api-openapi.yml
  format: yaml
  label: HowToRomania BNR rates (free) API
  slug: howtoromania-io-bnr-rates-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-bnr-rates-free-api-openapi.yml
- filename: howtoromania-io-companies-api-openapi.yml
  format: yaml
  label: HowToRomania Companies API
  slug: howtoromania-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-companies-api-openapi.yml
- filename: howtoromania-io-courts-api-openapi.yml
  format: yaml
  label: HowToRomania Courts API
  slug: howtoromania-io-courts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-courts-api-openapi.yml
- filename: howtoromania-io-e-factura-api-openapi.yml
  format: yaml
  label: HowToRomania E Factura API
  slug: howtoromania-io-e-factura-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-e-factura-api-openapi.yml
- filename: howtoromania-io-keys-api-openapi.yml
  format: yaml
  label: HowToRomania Keys API
  slug: howtoromania-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-keys-api-openapi.yml
- filename: howtoromania-io-legislation-api-openapi.yml
  format: yaml
  label: HowToRomania Legislation API
  slug: howtoromania-io-legislation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-legislation-api-openapi.yml
- filename: howtoromania-io-me-api-openapi.yml
  format: yaml
  label: HowToRomania Me API
  slug: howtoromania-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-me-api-openapi.yml
- filename: howtoromania-io-pricing-api-openapi.yml
  format: yaml
  label: HowToRomania Pricing API
  slug: howtoromania-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-pricing-api-openapi.yml
- filename: howtoromania-io-validation-api-openapi.yml
  format: yaml
  label: HowToRomania Validation API
  slug: howtoromania-io-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-validation-api-openapi.yml
- filename: howtoromania-io-base-data-free-api-openapi.yml
  format: yaml
  label: HowToRomania Base data (free) API
  slug: howtoromania-io-base-data-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-base-data-free-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You must configure appropriate safeguards, limits and human oversight for any Agent you connect to the Service.
  agent_onboarding:
    stance: conditional
    text: whether directly or through an Agent, in order to obtain additional free credits
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You may connect the Service to AI agents, assistants, large language models or automations, including via the MCP server
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://howtoromania.io/llms.txt
    x-probed: https://howtoromania.io
  train_ai:
    stance: prohibited
    text: as training or grounding data for another product or model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: howtoromania-io
provenance_date: '2026-11-09'
provider_name: HowToRomania
provider_slug: howtoromania-io
slug: howtoromania-io-ai-preferences
source_date: '2026-11-09'
source_filename: howtoromania-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://howtoromania.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: howtoromania-io\naid: howtoromania-io\nurl: https://howtoromania.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: as training or grounding data for another product or model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You may connect the Service to AI agents, assistants, large language models or automations, including via\n    the MCP server\nagent_onboarding:\n  stance: conditional\n  text: whether directly or through an Agent, in order to obtain additional free credits\nagent_actions:\n  stance: conditional\n  text: You must configure\
  \ appropriate safeguards, limits and human oversight for any Agent you connect to the Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://howtoromania.io/llms.txt\n  x-probed: https://howtoromania.io\n"
source_yaml_url: https://artifacts.apis.io/howtoromania-io/ai-preferences/howtoromania-io-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from howtoromania-io's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data
- Finance
- Legal
- Artificial Intelligence
---
