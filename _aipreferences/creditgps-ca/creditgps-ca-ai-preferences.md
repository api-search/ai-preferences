---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: reverse-engineer, scrape, or copy the Service except as permitted by law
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
    llms_txt_url: https://creditgps.ca/llms.txt
    x-probed: https://creditgps.ca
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
name: Credit GPS
provenance_date: '2026-11-09'
provider_name: Credit GPS
provider_slug: creditgps-ca
slug: creditgps-ca-ai-preferences
source_date: '2026-11-09'
source_filename: creditgps-ca-ai-preferences.yml
source_heading: AI Preferences
source_page: https://creditgps.ca/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Credit GPS\naid: creditgps-ca\nurl: https://creditgps.ca/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: reverse-engineer, scrape, or copy the Service except as permitted by law\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://creditgps.ca/llms.txt\n  x-probed: https://creditgps.ca\n"
source_yaml_url: https://artifacts.apis.io/creditgps-ca/ai-preferences/creditgps-ca-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Credit GPS's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Credit Score
- Personal Finance
- Fintech
- Canada
- Credit Cards
- Financial Education
---
