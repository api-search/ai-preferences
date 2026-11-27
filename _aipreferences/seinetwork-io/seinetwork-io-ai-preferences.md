---
api_specs:
- filename: seinetwork-io-openapi-generated.yml
  format: yaml
  label: Sei API
  slug: seinetwork-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seinetwork-io/openapi/_ae-authored/seinetwork-io-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (i) conduct, facilitate, authorize, or permit any text or data mining or web scraping, (ii) impose an unreasonable or disproportionately large load on our infrastructure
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
    llms_txt_url: https://www.sei.io/llms.txt
    x-probed: https://seinetwork.io
  train_ai:
    stance: prohibited
    text: (i) conduct, facilitate, authorize, or permit any text or data mining or web scraping
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sei
provenance_date: '2026-11-10'
provider_name: Sei
provider_slug: seinetwork-io
slug: seinetwork-io-ai-preferences
source_date: '2026-11-10'
source_filename: seinetwork-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://dashboard.sei.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sei\naid: seinetwork-io\nurl: https://dashboard.sei.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: (i) conduct, facilitate, authorize, or permit any text or data mining or web scraping\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (i) conduct, facilitate, authorize, or permit any text or data mining or web scraping, (ii) impose an unreasonable\n    or disproportionately large load on our infrastructure\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.sei.io/llms.txt\n  x-probed: https://seinetwork.io\n"
source_yaml_url: https://artifacts.apis.io/seinetwork-io/ai-preferences/seinetwork-io-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Sei's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Blockchain
- Infrastructure
- Finance
- DeFi
---
