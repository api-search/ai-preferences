---
api_specs:
- filename: alien-openapi-generated.yml
  format: yaml
  label: Alien API
  slug: alien-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alien/openapi/_ae-authored/alien-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Alien Agent acts only on your instructions and on automations you have turned on, and you can disconnect an account at any time.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: If you ask your agent to make a purchase or enter into another transaction with a third party, the transaction is between you and that third party.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://alien.org/llms.txt
    x-probed: https://alien.org
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: Use Output to train, distill or fine-tune any AI model that competes with Alien Agent
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Alien
provenance_date: '2026-11-09'
provider_name: Alien
provider_slug: alien
slug: alien-ai-preferences
source_date: '2026-11-09'
source_filename: alien-ai-preferences.yml
source_heading: AI Preferences
source_page: https://alien.org/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Alien\naid: alien\nurl: https://alien.org/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: Use Output to train, distill or fine-tune any AI model that competes with Alien Agent\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Alien Agent acts only on your instructions and on automations you have turned on, and you can disconnect\n    an account at any time.\nagent_purchases:\n  stance: conditional\n  text: If you ask your agent to make\
  \ a purchase or enter into another transaction with a third party, the transaction\n    is between you and that third party.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://alien.org/llms.txt\n  x-probed: https://alien.org\n"
source_yaml_url: https://artifacts.apis.io/alien/ai-preferences/alien-ai-preferences.yml
stated_fields:
- train_genai
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Alien's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cryptocurrency
- Identity
- Authentication
- OAuth
- OpenID Connect
- Proof of Humanity
- Blockchain
- Solana
- Agents
---
