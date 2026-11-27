---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: automatisierte Skripte oder Bots einzusetzen, um Inhalte abzufragen oder Aktionen ohne Zustimmung von Dryft auszuführen
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Für die Erbringung von Leistungen, die auf künstlicher Intelligenz basieren, diese nutzen oder einschließen („KI-Funktionen“) nutzt Dryft teilweise Sprachmodelle
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://dryft.ai
  train_ai:
    stance: conditional
    text: nutzt Dryft ausgewählte Informationen (Nutzerfeedback, Reaktion auf Vorschläge, Nutzungsinformationen wie Klickpfade und Nutzungsdauer einzelner Inhalte, zusammen „Trainingsinformationen“) für das Training der KI-Funktionen
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Dryft
provenance_date: '2026-11-09'
provider_name: Dryft
provider_slug: dryft
slug: dryft-ai-preferences
source_date: '2026-11-09'
source_filename: dryft-ai-preferences.yml
source_heading: AI Preferences
source_page: https://dryft.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dryft\naid: dryft\nurl: https://dryft.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: nutzt Dryft ausgewählte Informationen (Nutzerfeedback, Reaktion auf Vorschläge, Nutzungsinformationen wie\n    Klickpfade und Nutzungsdauer einzelner Inhalte, zusammen „Trainingsinformationen“) für das Training der KI-Funktionen\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Für die Erbringung von Leistungen, die auf künstlicher Intelligenz basieren, diese nutzen oder einschließen\n    („KI-Funktionen“) nutzt Dryft teilweise Sprachmodelle\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: automatisierte Skripte oder Bots einzusetzen, um Inhalte abzufragen oder Aktionen ohne Zustimmung von Dryft\n    auszuführen\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://dryft.ai\n"
source_yaml_url: https://artifacts.apis.io/dryft/ai-preferences/dryft-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Dryft's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Manufacturing
- Supply Chain
- Procurement
- Automation
- ERP
- AI Agents
---
