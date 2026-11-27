---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: ninguna herramienta escribe datos de tu despacho sin la aprobación de una persona
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: generación de texto para las funciones de Inteligencia Artificial
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://custodio.legal/llms.txt
    x-probed: https://custodio.legal
  train_ai:
    stance: prohibited
    text: no entrenamos modelos con ellos
  train_genai:
    stance: prohibited
    text: no entrenamos modelos con ellos
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Custodio Legal
provenance_date: '2026-11-09'
provider_name: Custodio Legal
provider_slug: custodio-legal
slug: custodio-legal-ai-preferences
source_date: '2026-11-09'
source_filename: custodio-legal-ai-preferences.yml
source_heading: AI Preferences
source_page: https://custodio.legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Custodio Legal\naid: custodio-legal\nurl: https://custodio.legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: no entrenamos modelos con ellos\ntrain_genai:\n  stance: prohibited\n  text: no entrenamos modelos con ellos\nai_use:\n  stance: allowed\n  text: generación de texto para las funciones de Inteligencia Artificial\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: ninguna herramienta escribe datos de tu despacho sin la aprobación de una persona\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://custodio.legal/llms.txt\n  x-probed: https://custodio.legal\n"
source_yaml_url: https://artifacts.apis.io/custodio-legal/ai-preferences/custodio-legal-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Custodio Legal's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Legal
- Legal Tech
- Practice Management
- Judicial Monitoring
- Artificial Intelligence
- MCP
- Latin America
- Colombia
---
