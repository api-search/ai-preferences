---
claim_count: 2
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
    stance: conditional
    text: Der Auftraggeber kann den Einsatz von KI-Diensten für seine Daten jederzeit in Textform für die Zukunft ganz oder für einzelne Dienste, Systeme oder Arten von Informationen ausschließen.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://aureum-tech.com/llms.txt
    x-probed: https://aureum-tech.com
  train_ai:
    stance: conditional
    text: deren Anbieter vertraglich zusagt, Eingaben vertraulich zu behandeln und weder zum Anlernen noch zur Verbesserung seiner Modelle zu verwenden
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Aureum Technology GmbH
provenance_date: '2026-11-09'
provider_name: Aureum Technology GmbH
provider_slug: aureum-tech-com
slug: aureum-tech-com-ai-preferences
source_date: '2026-11-09'
source_filename: aureum-tech-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aureum-tech.com/agb
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aureum Technology GmbH\naid: aureum-tech-com\nurl: https://aureum-tech.com/agb\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: deren Anbieter vertraglich zusagt, Eingaben vertraulich zu behandeln und weder zum Anlernen noch zur Verbesserung\n    seiner Modelle zu verwenden\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Der Auftraggeber kann den Einsatz von KI-Diensten für seine Daten jederzeit in Textform für die Zukunft\n    ganz oder für einzelne Dienste, Systeme oder Arten von Informationen ausschließen.\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aureum-tech.com/llms.txt\n  x-probed: https://aureum-tech.com\n"
source_yaml_url: https://artifacts.apis.io/aureum-tech-com/ai-preferences/aureum-tech-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Aureum Technology GmbH's own page on 2026-11-09.
synthetic: false
tags:
- Company
- IT Services
- IT Support
- Germany
---
