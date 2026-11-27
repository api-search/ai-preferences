---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: L'extraction, par transfert permanent ou temporaire de la totalité ou d'une partie qualitativement ou quantitativement substantielle du contenu du DOMAINE, par tout moyen et sous toute forme que ce soit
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
    llms_txt_url: null
    x-probed: https://opendata.paris.fr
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
name: Paris Open Data
provenance_date: '2026-11-10'
provider_name: Paris Open Data
provider_slug: opendata-paris
slug: opendata-paris-ai-preferences
source_date: '2026-11-10'
source_filename: opendata-paris-ai-preferences.yml
source_heading: AI Preferences
source_page: https://opendata.paris.fr/terms/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Paris Open Data\naid: opendata-paris\nurl: https://opendata.paris.fr/terms/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: L'extraction, par transfert permanent ou temporaire de la totalité ou d'une partie qualitativement ou quantitativement\n    substantielle du contenu du DOMAINE, par tout moyen et sous toute forme que ce soit\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://opendata.paris.fr\n"
source_yaml_url: https://artifacts.apis.io/opendata-paris/ai-preferences/opendata-paris-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Paris Open Data's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Open Data
- Government
- Transparency
- Paris
---
