---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Si conectas tu propio asistente (Claude, ChatGPT, Codex u otro), actúa en tu nombre y con tus permisos
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: el dinero — cobros y facturas — lo aprueba siempre una persona.
  ai_use:
    stance: allowed
    text: Los agentes generan sus respuestas con modelos de inteligencia artificial a partir de tus fuentes
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://darkfunnels.ai/llms.txt
    x-probed: https://darkfunnels.ai
  train_ai:
    stance: conditional
    text: Nos das una licencia limitada para alojarlos y procesarlos con el único fin de prestarte el servicio.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: darkfunnels-ai
provenance_date: '2026-11-09'
provider_name: darkfunnels-ai
provider_slug: darkfunnels-ai
slug: darkfunnels-ai-ai-preferences
source_date: '2026-11-09'
source_filename: darkfunnels-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://darkfunnels.ai/terminos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: darkfunnels-ai\naid: darkfunnels-ai\nurl: https://darkfunnels.ai/terminos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Nos das una licencia limitada para alojarlos y procesarlos con el único fin de prestarte el servicio.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Los agentes generan sus respuestas con modelos de inteligencia artificial a partir de tus fuentes\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Si conectas tu propio asistente (Claude, ChatGPT, Codex u otro), actúa en tu nombre\
  \ y con tus permisos\nagent_purchases:\n  stance: prohibited\n  text: el dinero — cobros y facturas — lo aprueba siempre una persona.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://darkfunnels.ai/llms.txt\n  x-probed: https://darkfunnels.ai\n"
source_yaml_url: https://artifacts.apis.io/darkfunnels-ai/ai-preferences/darkfunnels-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from darkfunnels-ai's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- WhatsApp
- Sales Automation
- Peru
- Automation
---
