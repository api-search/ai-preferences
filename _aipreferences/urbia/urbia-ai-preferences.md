---
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.urbia.de
  train_ai:
    stance: prohibited
    text: Die Nutzung sämtlicher Inhalte dieses Angebots (insbesondere Texte, Bilder, Grafiken, Videos, Audioinhalte und sonstiger begleitender Daten) für kommerzielles Text- und Data-Mining im Sinne des § 44b UrhG ist nicht gestattet.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Urbia
provenance_date: '2026-11-10'
provider_name: Urbia
provider_slug: urbia
slug: urbia-ai-preferences
source_date: '2026-11-10'
source_filename: urbia-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.eltern.de/services/urbia-community-nutzungsbedingungen-13857662.html?has_header=0
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Urbia\naid: urbia\nurl: https://www.eltern.de/services/urbia-community-nutzungsbedingungen-13857662.html?has_header=0\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Die Nutzung sämtlicher Inhalte dieses Angebots (insbesondere Texte, Bilder, Grafiken, Videos, Audioinhalte\n    und sonstiger begleitender Daten) für kommerzielles Text- und Data-Mining im Sinne des § 44b UrhG ist nicht\n    gestattet.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.urbia.de\n"
source_yaml_url: https://artifacts.apis.io/urbia/ai-preferences/urbia-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Urbia's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Parenting
- Family
- Community
- Forums
- Pregnancy
- Media
- Germany
---
