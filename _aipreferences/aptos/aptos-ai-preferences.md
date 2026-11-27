---
api_specs:
- filename: aptos-accounts-api-openapi.yml
  format: yaml
  label: Aptos Accounts API
  slug: aptos-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptos/openapi/aptos-accounts-api-openapi.yml
- filename: aptos-blocks-api-openapi.yml
  format: yaml
  label: Aptos Blocks API
  slug: aptos-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptos/openapi/aptos-blocks-api-openapi.yml
- filename: aptos-events-api-openapi.yml
  format: yaml
  label: Aptos Events API
  slug: aptos-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptos/openapi/aptos-events-api-openapi.yml
- filename: aptos-general-api-openapi.yml
  format: yaml
  label: Aptos General API
  slug: aptos-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptos/openapi/aptos-general-api-openapi.yml
- filename: aptos-tables-api-openapi.yml
  format: yaml
  label: Aptos Tables API
  slug: aptos-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptos/openapi/aptos-tables-api-openapi.yml
- filename: aptos-transactions-api-openapi.yml
  format: yaml
  label: Aptos Transactions API
  slug: aptos-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptos/openapi/aptos-transactions-api-openapi.yml
- filename: aptos-view-api-openapi.yml
  format: yaml
  label: Aptos View API
  slug: aptos-view-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptos/openapi/aptos-view-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any automated use of the system other than through our published APIs with credentials we issue, such as using scripts, robots, spiders, scrapers, data-mining tools or similar data gathering and extraction tools
  agent_onboarding:
    stance: prohibited
    text: creating an account by automated means or under false pretenses, including to obtain additional free Credits or to evade usage limits
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://aptos.dev/llms.txt
    x-probed: https://aptos.dev
  train_ai:
    stance: prohibited
    text: Aptos does not use Inputs or Outputs to train, fine-tune or improve any model, and does not otherwise use, publish or distribute them.
  train_genai:
    stance: prohibited
    text: Use the Services, any Output or any data derived therefrom to train, fine-tune, distill or otherwise transfer knowledge to any machine-learning model, neural network or AIsystem
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Aptos
provenance_date: '2026-11-09'
provider_name: Aptos
provider_slug: aptos
slug: aptos-ai-preferences
source_date: '2026-11-09'
source_filename: aptos-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aptoslabs.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aptos\naid: aptos\nurl: https://aptoslabs.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Aptos does not use Inputs or Outputs to train, fine-tune or improve any model, and does not otherwise use,\n    publish or distribute them.\ntrain_genai:\n  stance: prohibited\n  text: Use the Services, any Output or any data derived therefrom to train, fine-tune, distill or otherwise transfer\n    knowledge to any machine-learning model, neural network or AIsystem\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating an\
  \ account by automated means or under false pretenses, including to obtain additional free Credits\n    or to evade usage limits\nagent_actions:\n  stance: prohibited\n  text: Engage in any automated use of the system other than through our published APIs with credentials we issue,\n    such as using scripts, robots, spiders, scrapers, data-mining tools or similar data gathering and extraction\n    tools\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://aptos.dev/llms.txt\n  x-probed: https://aptos.dev\n"
source_yaml_url: https://artifacts.apis.io/aptos/ai-preferences/aptos-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Aptos's own page on 2026-11-09.
synthetic: false
tags:
- Blockchain
- Web3
- Move
- Layer 1
- Cryptocurrency
- NFT
- Smart Contracts
- DeFi
- Transaction
- Account
- GraphQL
- gRPC
---
