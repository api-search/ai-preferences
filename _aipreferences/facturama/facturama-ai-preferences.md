---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: El Usuario acepta no acceder a El Sitio por cualquier otro medio distinto de la interfaz provista por FACTURAMA.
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
    llms_txt_url: https://facturama.mx/llms.txt
    x-probed: https://facturama.mx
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
name: Facturama
provenance_date: '2026-11-09'
provider_name: Facturama
provider_slug: facturama
slug: facturama-ai-preferences
source_date: '2026-11-09'
source_filename: facturama-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cdnfacturama.azureedge.net/content/docs/Facturama-terminos-y-condiciones-del-servicio.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Facturama\naid: facturama\nurl: https://cdnfacturama.azureedge.net/content/docs/Facturama-terminos-y-condiciones-del-servicio.pdf\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: El Usuario acepta no acceder a El Sitio por cualquier otro medio distinto de la interfaz provista por FACTURAMA.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n\
  \  ai_txt_url: null\n  llms_txt_url: https://facturama.mx/llms.txt\n  x-probed: https://facturama.mx\n"
source_yaml_url: https://artifacts.apis.io/facturama/ai-preferences/facturama-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Facturama's own page on 2026-11-09.
synthetic: false
tags:
- Company
- E-Invoicing
- CFDI
- Mexico
- Tax Compliance
- SAT
- Billing
- Payroll
- Finance
- REST API
---
