---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Insbesondere ist der automatisierte Zugriff auf das Portal (sog. Screen Scraping) nicht gestattet.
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
    x-probed: https://fincompare.de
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
name: Fincompare
provenance_date: '2026-11-09'
provider_name: Fincompare
provider_slug: fincompare
slug: fincompare-ai-preferences
source_date: '2026-11-09'
source_filename: fincompare-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fincompare.de/agb
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fincompare\naid: fincompare\nurl: https://fincompare.de/agb\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Insbesondere ist der automatisierte Zugriff auf das Portal (sog. Screen Scraping) nicht gestattet.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://fincompare.de\n"
source_yaml_url: https://artifacts.apis.io/fincompare/ai-preferences/fincompare-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Fincompare's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Financing
- SME Lending
- Fintech
- Loans
- Comparison Marketplace
- Banking
- Factoring
- Leasing
- Germany
---
