---
api_specs:
- filename: mnemoverse-com-health-api-openapi.yml
  format: yaml
  label: Mnemoverse Health API
  slug: mnemoverse-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mnemoverse-com/openapi/mnemoverse-com-health-api-openapi.yml
- filename: mnemoverse-com-memory-api-openapi.yml
  format: yaml
  label: Mnemoverse Memory API
  slug: mnemoverse-com-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mnemoverse-com/openapi/mnemoverse-com-memory-api-openapi.yml
- filename: mnemoverse-com-memory-v1-api-openapi.yml
  format: yaml
  label: Mnemoverse Memory V1 API
  slug: mnemoverse-com-memory-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mnemoverse-com/openapi/mnemoverse-com-memory-v1-api-openapi.yml
- filename: mnemoverse-com-vault-api-openapi.yml
  format: yaml
  label: Mnemoverse Vault API
  slug: mnemoverse-com-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mnemoverse-com/openapi/mnemoverse-com-vault-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: allowed
    text: You and the agents you connect can store memories, retrieve them in later sessions and from other tools
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: sends source and review context to model providers
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://mnemoverse.com/docs/llms.txt
    x-probed: https://mnemoverse.com
  train_ai:
    stance: prohibited
    text: We do not train on your content.
  train_genai:
    stance: prohibited
    text: We do not train on your content.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mnemoverse
provenance_date: '2026-11-10'
provider_name: Mnemoverse
provider_slug: mnemoverse-com
slug: mnemoverse-com-ai-preferences
source_date: '2026-11-10'
source_filename: mnemoverse-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mnemoverse.com/docs/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mnemoverse\naid: mnemoverse-com\nurl: https://mnemoverse.com/docs/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not train on your content.\ntrain_genai:\n  stance: prohibited\n  text: We do not train on your content.\nai_use:\n  stance: conditional\n  text: sends source and review context to model providers\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: You and the agents you connect can store memories, retrieve them in later sessions and from other tools\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://mnemoverse.com/docs/llms.txt\n  x-probed: https://mnemoverse.com\n"
source_yaml_url: https://artifacts.apis.io/mnemoverse-com/ai-preferences/mnemoverse-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Mnemoverse's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Memory
- Persistent
---
