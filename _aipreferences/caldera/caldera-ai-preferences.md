---
api_specs:
- filename: caldera-openapi-generated.yml
  format: yaml
  label: Caldera API
  slug: caldera-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caldera/openapi/_ae-authored/caldera-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Site, or to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Site
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Site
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
    llms_txt_url: null
    x-probed: https://caldera.xyz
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
name: Caldera
provenance_date: '2026-11-09'
provider_name: Caldera
provider_slug: caldera
slug: caldera-ai-preferences
source_date: '2026-11-09'
source_filename: caldera-ai-preferences.yml
source_heading: AI Preferences
source_page: https://caldera.xyz/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Caldera\naid: caldera\nurl: https://caldera.xyz/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Site\nagent_actions:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Site, or to generate automated\n    searches, requests, or queries to (or to strip, scrape, or mine data from) the Site\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://caldera.xyz\n"
source_yaml_url: https://artifacts.apis.io/caldera/ai-preferences/caldera-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Caldera's own page on 2026-11-09.
synthetic: false
tags:
- Blockchain
- Interoperability
- Ethereum
- DeFi
- Platform
---
