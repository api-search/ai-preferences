---
api_specs:
- filename: minubo-auth-api-openapi.yml
  format: yaml
  label: Minubo Auth API
  slug: minubo-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minubo/openapi/minubo-auth-api-openapi.yml
- filename: minubo-data-api-openapi.yml
  format: yaml
  label: Minubo Data API
  slug: minubo-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minubo/openapi/minubo-data-api-openapi.yml
- filename: minubo-etl-api-openapi.yml
  format: yaml
  label: Minubo ETL API
  slug: minubo-etl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minubo/openapi/minubo-etl-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Verbindet der Kunde ein von ihm selbst betriebenes oder lizenziertes KI-System über eine von minubo bereitgestellte Schnittstelle mit der Datenplattform
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Der Kunde kann die KI-Funktionalitäten über einen separaten Opt-In in den Admin-Einstellungen seines Accounts aktivieren
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.minubo.com
  train_ai:
    stance: conditional
    text: minubo verwendet Kundendaten nicht zum Training eigener KI-Modelle, sofern nicht gesondert vereinbart
  train_genai:
    stance: prohibited
    text: minubo setzt nur KI-Dienstleister ein, mit denen vereinbart ist, dass Kundendaten nicht zum Training oder zur Verbesserung ihrer Modelle verwendet werden.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Minubo
provenance_date: '2026-11-10'
provider_name: Minubo
provider_slug: minubo
slug: minubo-ai-preferences
source_date: '2026-11-10'
source_filename: minubo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.minubo.com/de/agb
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Minubo\naid: minubo\nurl: https://www.minubo.com/de/agb\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: minubo verwendet Kundendaten nicht zum Training eigener KI-Modelle, sofern nicht gesondert vereinbart\ntrain_genai:\n  stance: prohibited\n  text: minubo setzt nur KI-Dienstleister ein, mit denen vereinbart ist, dass Kundendaten nicht zum Training oder\n    zur Verbesserung ihrer Modelle verwendet werden.\nai_use:\n  stance: conditional\n  text: Der Kunde kann die KI-Funktionalitäten über einen separaten Opt-In in den Admin-Einstellungen seines Accounts\n    aktivieren\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Verbindet der Kunde ein von ihm selbst betriebenes oder lizenziertes KI-System über eine von minubo bereitgestellte\n    Schnittstelle mit der Datenplattform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.minubo.com\n"
source_yaml_url: https://artifacts.apis.io/minubo/ai-preferences/minubo-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Minubo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- E-Commerce
- Business Intelligence
- Analytics
- Retail
- Data
- ETL
- Reporting
---
