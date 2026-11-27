---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Asystent głosowy wykonuje operacje na danych księgowych Użytkownika wyłącznie na jego polecenie, w ramach uprawnień wynikających z planu subskrypcji.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: System umożliwia integrację systemów księgowych wFirma i Fakturownia z narzędziami sztucznej inteligencji poprzez protokół MCP
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://fakto.app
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
name: fakto-app
provenance_date: '2026-11-09'
provider_name: fakto-app
provider_slug: fakto-app
slug: fakto-app-ai-preferences
source_date: '2026-11-09'
source_filename: fakto-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fakto.app/mcp/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: fakto-app\naid: fakto-app\nurl: https://fakto.app/mcp/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: System umożliwia integrację systemów księgowych wFirma i Fakturownia z narzędziami sztucznej inteligencji\n    poprzez protokół MCP\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Asystent głosowy wykonuje operacje na danych księgowych Użytkownika wyłącznie na jego polecenie, w ramach\n    uprawnień wynikających z planu subskrypcji.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://fakto.app\n"
source_yaml_url: https://artifacts.apis.io/fakto-app/ai-preferences/fakto-app-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from fakto-app's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Accounting
- Integration
- Poland
- Automation
---
