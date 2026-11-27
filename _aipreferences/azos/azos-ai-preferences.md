---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: você concorda que não irá usar robôs, sistemas de varredura e armazenamento de dados, links escondidos ou qualquer outro recurso, ferramenta, programa, algoritmo ou método coletor/extrator de dados automático para acessar, adquirir, copiar ou monitorar nossa plataforma, sem permissão expressa e por escrito.
  agent_onboarding:
    stance: prohibited
    text: Você não deve criar contas através de meios não autorizados, incluindo, mas não se limitando a utilizar um dispositivo automático.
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
    llms_txt_url: https://www.azos.com.br/llms.txt
    x-probed: https://azos.com.br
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
name: Azos
provenance_date: '2026-11-09'
provider_name: Azos
provider_slug: azos
slug: azos-ai-preferences
source_date: '2026-11-09'
source_filename: azos-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.azos.com.br/termos-de-uso
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Azos\naid: azos\nurl: https://www.azos.com.br/termos-de-uso\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Você não deve criar contas através de meios não autorizados, incluindo, mas não se limitando a utilizar\n    um dispositivo automático.\nagent_actions:\n  stance: prohibited\n  text: você concorda que não irá usar robôs, sistemas de varredura e armazenamento de dados, links escondidos ou\n    qualquer outro recurso, ferramenta, programa,\
  \ algoritmo ou método coletor/extrator de dados automático para\n    acessar, adquirir, copiar ou monitorar nossa plataforma, sem permissão expressa e por escrito.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.azos.com.br/llms.txt\n  x-probed: https://azos.com.br\n"
source_yaml_url: https://artifacts.apis.io/azos/ai-preferences/azos-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Azos's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Insurance
- Insurtech
- Life Insurance
- Brazil
- Financial Services
- Digital Insurance
---
