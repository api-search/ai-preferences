---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Criar, alterar ou publicar uma vaga, enviar um convite e enviar uma mensagem de texto exigem uma confirmação da família em página autenticada da Babá Certa.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: O perfil publicado pode aparecer no site público da Babá Certa, em sites parceiros e em integrações como ChatGPT, Gemini, Claude (da Anthropic) e outras IAs.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://babacerta.com.br/llms.txt
    x-probed: https://babacerta.com.br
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
name: Babá Certa
provenance_date: '2026-11-09'
provider_name: Babá Certa
provider_slug: babacerta-com-br
slug: babacerta-com-br-ai-preferences
source_date: '2026-11-09'
source_filename: babacerta-com-br-ai-preferences.yml
source_heading: AI Preferences
source_page: https://babacerta.com.br/termos-de-uso/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Babá Certa\naid: babacerta-com-br\nurl: https://babacerta.com.br/termos-de-uso/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: O perfil publicado pode aparecer no site público da Babá Certa, em sites parceiros e em integrações como\n    ChatGPT, Gemini, Claude (da Anthropic) e outras IAs.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Criar, alterar ou publicar uma vaga, enviar um convite e enviar uma mensagem de texto exigem uma confirmação\n\
  \    da família em página autenticada da Babá Certa.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://babacerta.com.br/llms.txt\n  x-probed: https://babacerta.com.br\n"
source_yaml_url: https://artifacts.apis.io/babacerta-com-br/ai-preferences/babacerta-com-br-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Babá Certa's own page on 2026-11-09.
synthetic: false
tags:
- Babysitting
- Marketplace
- Verification
- Brazil
- Childcare
---
