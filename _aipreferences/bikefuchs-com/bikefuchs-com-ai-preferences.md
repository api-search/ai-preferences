---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Wir behalten uns vor, den Zugang bei missbräuchlicher Nutzung einzuschränken.
  agent_onboarding:
    stance: allowed
    text: Die Nutzung ist kostenlos und erfordert keine Registrierung.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Der Bikefuchs MCP-Server ermöglicht KI-Assistenten den Zugriff auf unseren Preisvergleich.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://bikefuchs.com/llms.txt
    x-probed: https://bikefuchs.com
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
name: Bikefuchs
provenance_date: '2026-11-09'
provider_name: Bikefuchs
provider_slug: bikefuchs-com
slug: bikefuchs-com-ai-preferences
source_date: '2026-11-09'
source_filename: bikefuchs-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bikefuchs.com/nutzungsbedingungen
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bikefuchs\naid: bikefuchs-com\nurl: https://bikefuchs.com/nutzungsbedingungen\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Der Bikefuchs MCP-Server ermöglicht KI-Assistenten den Zugriff auf unseren Preisvergleich.\nagent_onboarding:\n  stance: allowed\n  text: Die Nutzung ist kostenlos und erfordert keine Registrierung.\nagent_actions:\n  stance: conditional\n  text: Wir behalten uns vor, den Zugang bei missbräuchlicher Nutzung einzuschränken.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bikefuchs.com/llms.txt\n  x-probed: https://bikefuchs.com\n"
source_yaml_url: https://artifacts.apis.io/bikefuchs-com/ai-preferences/bikefuchs-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Bikefuchs's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- E-Commerce
- Price Comparison
- Bicycles
- Shopping
---
