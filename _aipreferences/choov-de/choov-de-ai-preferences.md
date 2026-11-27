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
    stance: allowed
    text: Choov betreibt einen KI-nativen Marktplatz, der Produkt- und Tarifdaten über das Model Context Protocol (MCP) an KI-Assistenten wie ChatGPT, Claude oder Cursor ausliefert.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.choov.de/llms.txt
    x-probed: https://choov.de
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
name: Choov
provenance_date: '2026-11-09'
provider_name: Choov
provider_slug: choov-de
slug: choov-de-ai-preferences
source_date: '2026-11-09'
source_filename: choov-de-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.choov.de/agb.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Choov\naid: choov-de\nurl: https://www.choov.de/agb.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Choov betreibt einen KI-nativen Marktplatz, der Produkt- und Tarifdaten über das Model Context Protocol\n    (MCP) an KI-Assistenten wie ChatGPT, Claude oder Cursor ausliefert.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.choov.de/llms.txt\n  x-probed: https://choov.de\n"
source_yaml_url: https://artifacts.apis.io/choov-de/ai-preferences/choov-de-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Choov's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Energy
- Electricity
- Tariff Comparison
- MCP
- AI Agents
- Marketplace
- Germany
---
