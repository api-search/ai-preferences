---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Intentar manipular, eludir, engañar o alterar el comportamiento de los Agentes Automatizados o de las herramientas de inteligencia artificial mediante instrucciones engañosas, técnicas de inyección de prompts (prompt injection)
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
    llms_txt_url: https://numbi.ai/llms.txt
    x-probed: https://numbi.ai
  train_ai:
    stance: prohibited
    text: Extraer, copiar o intentar replicar los modelos de IA, prompts, bases de conocimiento o flujos de automatización de Numbi, o utilizarlos para entrenar o desarrollar sistemas de inteligencia artificial propios o de terceros.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Numbi
provenance_date: '2026-11-10'
provider_name: Numbi
provider_slug: numbi
slug: numbi-ai-preferences
source_date: '2026-11-10'
source_filename: numbi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://numbi.ai/terminos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Numbi\naid: numbi\nurl: https://numbi.ai/terminos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Extraer, copiar o intentar replicar los modelos de IA, prompts, bases de conocimiento o flujos de automatización\n    de Numbi, o utilizarlos para entrenar o desarrollar sistemas de inteligencia artificial propios o de terceros.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Intentar manipular, eludir, engañar o alterar el comportamiento\
  \ de los Agentes Automatizados o de las herramientas\n    de inteligencia artificial mediante instrucciones engañosas, técnicas de inyección de prompts (prompt injection)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://numbi.ai/llms.txt\n  x-probed: https://numbi.ai\n"
source_yaml_url: https://artifacts.apis.io/numbi/ai-preferences/numbi-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Numbi's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Accounting
- Payroll
- Tax Compliance
- Bookkeeping
- Colombia
---
