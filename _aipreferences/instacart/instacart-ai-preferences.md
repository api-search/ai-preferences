---
api_specs:
- filename: instacart-authentication-api-openapi.yml
  format: yaml
  label: instacart Authentication API
  slug: instacart-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instacart/openapi/instacart-authentication-api-openapi.yml
- filename: instacart-chat-api-openapi.yml
  format: yaml
  label: instacart Chat API
  slug: instacart-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instacart/openapi/instacart-chat-api-openapi.yml
- filename: instacart-delivery-api-openapi.yml
  format: yaml
  label: instacart Delivery API
  slug: instacart-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instacart/openapi/instacart-delivery-api-openapi.yml
- filename: instacart-items-api-openapi.yml
  format: yaml
  label: instacart Items API
  slug: instacart-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instacart/openapi/instacart-items-api-openapi.yml
- filename: instacart-last-mile-delivery-api-openapi.yml
  format: yaml
  label: instacart Last Mile Delivery API
  slug: instacart-last-mile-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instacart/openapi/instacart-last-mile-delivery-api-openapi.yml
- filename: instacart-orders-api-openapi.yml
  format: yaml
  label: instacart Orders API
  slug: instacart-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instacart/openapi/instacart-orders-api-openapi.yml
- filename: instacart-pickup-api-openapi.yml
  format: yaml
  label: instacart Pickup API
  slug: instacart-pickup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instacart/openapi/instacart-pickup-api-openapi.yml
- filename: instacart-products-api-openapi.yml
  format: yaml
  label: instacart Products API
  slug: instacart-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instacart/openapi/instacart-products-api-openapi.yml
- filename: instacart-replacements-api-openapi.yml
  format: yaml
  label: instacart Replacements API
  slug: instacart-replacements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instacart/openapi/instacart-replacements-api-openapi.yml
- filename: instacart-rest-api-openapi.yml
  format: yaml
  label: instacart Rest API
  slug: instacart-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instacart/openapi/instacart-rest-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not authorize, permit, enable, deploy, delegate to, or otherwise cause any Automated System to access or operate the Services through your account unless Instacart has expressly authorized that access.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Some parts of the Services use automated systems and means—including large language models, agentic AI, and other AI technologies (“AI Features”)
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.instacart.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: to create, train, fine-tune, refine, test, or improve any machine-learning model, large-language model (LLM), or other AI system, including for research, open-source, or non-commercial purposes.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Instacart
provenance_date: '2026-11-09'
provider_name: Instacart
provider_slug: instacart
slug: instacart-ai-preferences
source_date: '2026-11-09'
source_filename: instacart-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.instacart.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Instacart\naid: instacart\nurl: https://www.instacart.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\n  sources:\n  - https://docs.instacart.com/developer_platform_api/guide/terms_and_policies/developer_terms\n  - https://www.instacart.com/terms\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: to create, train, fine-tune, refine, test, or improve any machine-learning model, large-language model (LLM),\n    or other AI system, including for research, open-source, or non-commercial purposes.\nai_use:\n  stance: conditional\n  text: Some parts of the Services\
  \ use automated systems and means—including large language models, agentic AI,\n    and other AI technologies (“AI Features”)\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not authorize, permit, enable, deploy, delegate to, or otherwise cause any Automated System to access\n    or operate the Services through your account unless Instacart has expressly authorized that access.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.instacart.com\n"
source_yaml_url: https://artifacts.apis.io/instacart/ai-preferences/instacart-ai-preferences.yml
stated_fields:
- train_genai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Instacart's own page on 2026-11-09.
synthetic: false
tags:
- Grocery
- E-Commerce
- Marketplace
- Retail
- Logistics
- Last Mile Delivery
- Fulfillment
- Catalog
- Advertising
- Agents
- MCP
- Agentic Commerce
---
