---
api_specs:
- filename: dappier-app-api-openapi.yml
  format: yaml
  label: Dappier App API
  slug: dappier-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dappier/openapi/dappier-app-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: The storefront handles payment itself, so purchases work without calling API endpoints directly.
  agent_onboarding:
    stance: allowed
    text: Dappier sells to AI agents - no signup
  agent_purchases:
    stance: allowed
    text: Agents can purchase autonomously or with their human's approval, with a range of payment methods
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://dappier.com/llms.txt
    x-probed: https://dappier.com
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
name: Dappier
provenance_date: '2026-11-09'
provider_name: Dappier
provider_slug: dappier
slug: dappier-ai-preferences
source_date: '2026-11-09'
source_filename: dappier-ai-preferences.yml
source_heading: AI Preferences
source_page: https://dappier.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dappier\naid: dappier\nurl: https://dappier.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: Dappier sells to AI agents - no signup\nagent_actions:\n  stance: allowed\n  text: The storefront handles payment itself, so purchases work without calling API endpoints directly.\nagent_purchases:\n  stance: allowed\n  text: Agents can purchase autonomously or with their human's approval, with a range of payment methods\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://dappier.com/llms.txt\n  x-probed: https://dappier.com\n"
source_yaml_url: https://artifacts.apis.io/dappier/ai-preferences/dappier-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Dappier's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Advertising
- Monetization
- Publishers
---
