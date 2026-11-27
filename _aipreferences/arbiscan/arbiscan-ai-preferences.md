---
api_specs:
- filename: arbiscan-accounts-api-openapi.yml
  format: yaml
  label: Arbiscan Accounts API
  slug: arbiscan-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arbiscan/openapi/arbiscan-accounts-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use of any screen-scrapers, hacks, spiders, robots, virus, worms, or any tool to access or attack our API Services or affiliated API Services.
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
    content_signals: true
    llms_txt_url: https://www.arbiscan.io/llms.txt
    x-probed: https://www.arbiscan.io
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
name: Arbiscan
provenance_date: '2026-11-09'
provider_name: Arbiscan
provider_slug: arbiscan
slug: arbiscan-ai-preferences
source_date: '2026-11-09'
source_filename: arbiscan-ai-preferences.yml
source_heading: AI Preferences
source_page: https://arbiscan.io/apiterms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Arbiscan\naid: arbiscan\nurl: https://arbiscan.io/apiterms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use of any screen-scrapers, hacks, spiders, robots, virus, worms, or any tool to access or attack our API\n    Services or affiliated API Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://www.arbiscan.io/llms.txt\n  x-probed: https://www.arbiscan.io\n"
source_yaml_url: https://artifacts.apis.io/arbiscan/ai-preferences/arbiscan-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Arbiscan's own page on 2026-11-09.
synthetic: false
tags:
- Blockchain
- Cryptocurrency
- Arbitrum
- Layer 2
- EVM
- Web3
---
