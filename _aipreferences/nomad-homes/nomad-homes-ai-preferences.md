---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (e) use the Platform for spam, scraping, harassment, or any unlawful purpose.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://nomadhomes.co
  train_ai:
    stance: conditional
    text: 'Remy AI may process Customer Data: (a) to provide and operate the Services; (b) to generate Outputs for Customer use; and (c) to improve and develop the Services, provided that such use is anonymised and aggregated where appropriate.'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Nomad Homes
provenance_date: '2026-11-10'
provider_name: Nomad Homes
provider_slug: nomad-homes
slug: nomad-homes-ai-preferences
source_date: '2026-11-10'
source_filename: nomad-homes-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.getremy.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nomad Homes\naid: nomad-homes\nurl: https://www.getremy.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: 'Remy AI may process Customer Data: (a) to provide and operate the Services; (b) to generate Outputs for\n    Customer use; and (c) to improve and develop the Services, provided that such use is anonymised and aggregated\n    where appropriate.'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (e) use the Platform for spam, scraping,\
  \ harassment, or any unlawful purpose.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://nomadhomes.co\n"
source_yaml_url: https://artifacts.apis.io/nomad-homes/ai-preferences/nomad-homes-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Nomad Homes's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Marketplace
- Real Estate
- PropTech
- Artificial Intelligence
- AI Assistant
- Productivity
---
