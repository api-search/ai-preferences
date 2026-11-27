---
api_specs:
- filename: bravos-ai-com-openapi-generated.yml
  format: yaml
  label: Bravos AI API
  slug: bravos-ai-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravos-ai-com/openapi/_ae-authored/bravos-ai-com-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Los chatbots creados mediante la plataforma generan respuestas de forma automática utilizando modelos de IA de terceros.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://bravos-ai.com/llms.txt
    x-probed: https://bravos-ai.com
  train_ai:
    stance: prohibited
    text: Bravos AI no utiliza las conversaciones de los Usuarios Finales ni los Datos de Entrenamiento del Cliente para entrenar o mejorar modelos de IA de uso general.
  train_genai:
    stance: prohibited
    text: Bravos AI no utiliza las conversaciones de los Usuarios Finales ni los Datos de Entrenamiento del Cliente para entrenar o mejorar modelos de IA de uso general.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bravos AI
provenance_date: '2026-11-09'
provider_name: Bravos AI
provider_slug: bravos-ai-com
slug: bravos-ai-com-ai-preferences
source_date: '2026-11-09'
source_filename: bravos-ai-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bravos-ai.com/legal/terminos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bravos AI\naid: bravos-ai-com\nurl: https://bravos-ai.com/legal/terminos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Bravos AI no utiliza las conversaciones de los Usuarios Finales ni los Datos de Entrenamiento del Cliente\n    para entrenar o mejorar modelos de IA de uso general.\ntrain_genai:\n  stance: prohibited\n  text: Bravos AI no utiliza las conversaciones de los Usuarios Finales ni los Datos de Entrenamiento del Cliente\n    para entrenar o mejorar modelos de IA de uso general.\nai_use:\n  stance: allowed\n  text: Los chatbots creados mediante la plataforma generan respuestas\
  \ de forma automática utilizando modelos de\n    IA de terceros.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bravos-ai.com/llms.txt\n  x-probed: https://bravos-ai.com\n"
source_yaml_url: https://artifacts.apis.io/bravos-ai-com/ai-preferences/bravos-ai-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Bravos AI's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Chatbots
- Customer Service
- E-Commerce
- Spanish
---
