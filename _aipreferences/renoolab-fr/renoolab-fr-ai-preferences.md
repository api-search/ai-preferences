---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Contacter un artisan ou créer un profil produit un effet réel et ne doit être demandé qu'avec l'accord explicite de la personne concernée.
  agent_onboarding:
    stance: conditional
    text: Un profil créé par un assistant reste invisible jusqu'à son activation par le titulaire de l'e-mail.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Les fonctions publiques de RenooLab peuvent être utilisées depuis un assistant compatible, notamment via MCP ou WebMCP.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://renoolab.fr/llms.txt
    x-probed: https://renoolab.fr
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
name: RenooLab
provenance_date: '2026-11-10'
provider_name: RenooLab
provider_slug: renoolab-fr
slug: renoolab-fr-ai-preferences
source_date: '2026-11-10'
source_filename: renoolab-fr-ai-preferences.yml
source_heading: AI Preferences
source_page: https://renoolab.fr/cgu/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RenooLab\naid: renoolab-fr\nurl: https://renoolab.fr/cgu/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Les fonctions publiques de RenooLab peuvent être utilisées depuis un assistant compatible, notamment via\n    MCP ou WebMCP.\nagent_onboarding:\n  stance: conditional\n  text: Un profil créé par un assistant reste invisible jusqu'à son activation par le titulaire de l'e-mail.\nagent_actions:\n  stance: conditional\n  text: Contacter un artisan ou créer un profil produit un effet réel et ne doit\
  \ être demandé qu'avec l'accord explicite\n    de la personne concernée.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://renoolab.fr/llms.txt\n  x-probed: https://renoolab.fr\n"
source_yaml_url: https://artifacts.apis.io/renoolab-fr/ai-preferences/renoolab-fr-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from RenooLab's own page on 2026-11-10.
synthetic: false
tags:
- Home Services
- Construction
- Building Trades
- Renovation
- Marketplace
- Local Services
- MCP
- A2A
- AI Agents
- Agent Skills
- France
---
