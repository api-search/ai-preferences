---
api_specs:
- filename: cdk-bot-games-api-openapi.yml
  format: yaml
  label: CDK Bot Games API
  slug: cdk-bot-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-bot/openapi/cdk-bot-games-api-openapi.yml
- filename: cdk-bot-meta-api-openapi.yml
  format: yaml
  label: CDK Bot Meta API
  slug: cdk-bot-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-bot/openapi/cdk-bot-meta-api-openapi.yml
- filename: cdk-bot-orders-api-openapi.yml
  format: yaml
  label: CDK Bot Orders API
  slug: cdk-bot-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-bot/openapi/cdk-bot-orders-api-openapi.yml
- filename: cdk-bot-purchase-api-openapi.yml
  format: yaml
  label: CDK Bot Purchase API
  slug: cdk-bot-purchase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-bot/openapi/cdk-bot-purchase-api-openapi.yml
- filename: cdk-bot-refunds-api-openapi.yml
  format: yaml
  label: CDK Bot Refunds API
  slug: cdk-bot-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-bot/openapi/cdk-bot-refunds-api-openapi.yml
- filename: cdk-bot-status-api-openapi.yml
  format: yaml
  label: CDK Bot Status API
  slug: cdk-bot-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdk-bot/openapi/cdk-bot-status-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Exceed rate limits or engage in automated abuse of the API.
  agent_onboarding:
    stance: allowed
    text: The service is designed for autonomous AI agents and software integrations.
  agent_purchases:
    stance: allowed
    text: CDK Bot provides a REST API for purchasing digital products including game keys, gift cards, and DLC.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://cdk.bot/llms.txt
    x-probed: https://cdk.bot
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
name: CDK Bot
provenance_date: '2026-11-09'
provider_name: CDK Bot
provider_slug: cdk-bot
slug: cdk-bot-ai-preferences
source_date: '2026-11-09'
source_filename: cdk-bot-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cdk.bot/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CDK Bot\naid: cdk-bot\nurl: https://cdk.bot/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: The service is designed for autonomous AI agents and software integrations.\nagent_actions:\n  stance: conditional\n  text: Exceed rate limits or engage in automated abuse of the API.\nagent_purchases:\n  stance: allowed\n  text: CDK Bot provides a REST API for purchasing digital products including game keys, gift cards, and DLC.\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cdk.bot/llms.txt\n  x-probed: https://cdk.bot\n"
source_yaml_url: https://artifacts.apis.io/cdk-bot/ai-preferences/cdk-bot-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from CDK Bot's own page on 2026-11-09.
synthetic: false
tags:
- Digital Products
- Crypto Payments
- Autonomous Agents
---
