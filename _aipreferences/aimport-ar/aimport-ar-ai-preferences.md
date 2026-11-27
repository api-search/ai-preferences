---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Raspado masivo del sitio o de la API por fuera de los límites de tu acceso, ni burlar los límites de uso por ningún medio.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Leer el sitio para responder una consulta —que es lo que hace un asistente conectado— sí está permitido; usarlo como material de entrenamiento, no.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://aimport.ar/llms.txt
    x-probed: https://aimport.ar
  train_ai:
    stance: prohibited
    text: Usar el contenido para entrenar modelos de aprendizaje automático.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AImport
provenance_date: '2026-11-09'
provider_name: AImport
provider_slug: aimport-ar
slug: aimport-ar-ai-preferences
source_date: '2026-11-09'
source_filename: aimport-ar-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aimport.ar/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AImport\naid: aimport-ar\nurl: https://aimport.ar/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Usar el contenido para entrenar modelos de aprendizaje automático.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Leer el sitio para responder una consulta —que es lo que hace un asistente conectado— sí está permitido;\n    usarlo como material de entrenamiento, no.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Raspado masivo del sitio o de la API por fuera de los límites de tu acceso, ni burlar\
  \ los límites de uso\n    por ningún medio.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://aimport.ar/llms.txt\n  x-probed: https://aimport.ar\n"
source_yaml_url: https://artifacts.apis.io/aimport-ar/ai-preferences/aimport-ar-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from AImport's own page on 2026-11-09.
synthetic: false
tags:
- Data
- Import
- Argentina
- Artificial Intelligence
- Analytics
---
