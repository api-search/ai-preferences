---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Aarven automatisiert auszulesen (Scraping, Crawling, Bots), ausser über die offizielle API und den MCP-Server im dokumentierten Rahmen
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
    llms_txt_url: https://aarven.ch/llms.txt
    x-probed: https://aarven.ch
  train_ai:
    stance: prohibited
    text: oder den Zugang dazu zu nutzen, ein konkurrierendes Produkt zu entwickeln oder zu trainieren
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Aarven
provenance_date: '2026-11-09'
provider_name: Aarven
provider_slug: aarven-ch
slug: aarven-ch-ai-preferences
source_date: '2026-11-09'
source_filename: aarven-ch-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aarven.ch/Agb
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aarven\naid: aarven-ch\nurl: https://aarven.ch/Agb\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: oder den Zugang dazu zu nutzen, ein konkurrierendes Produkt zu entwickeln oder zu trainieren\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Aarven automatisiert auszulesen (Scraping, Crawling, Bots), ausser über die offizielle API und den MCP-Server\n    im dokumentierten Rahmen\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aarven.ch/llms.txt\n  x-probed: https://aarven.ch\n"
source_yaml_url: https://artifacts.apis.io/aarven-ch/ai-preferences/aarven-ch-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Aarven's own page on 2026-11-09.
synthetic: false
tags:
- Accounting
- Artificial Intelligence
- Bookkeeping
- Swiss
- Finance
- Automation
---
