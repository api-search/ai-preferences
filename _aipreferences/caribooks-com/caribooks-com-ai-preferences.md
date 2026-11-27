---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, load-test, probe for vulnerabilities in or work around the limits of the Service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Some features use AI models that Caribooks chooses (Autopilot, reading and sorting documents, finding receipts in a connected mailbox, naming merchants on bank transactions).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://caribooks.com/llms.txt
    x-probed: https://caribooks.com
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
name: Peich Technologies Inc.
provenance_date: '2026-11-09'
provider_name: Peich Technologies Inc.
provider_slug: caribooks-com
slug: caribooks-com-ai-preferences
source_date: '2026-11-09'
source_filename: caribooks-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://caribooks.com/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Peich Technologies Inc.\naid: caribooks-com\nurl: https://caribooks.com/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Some features use AI models that Caribooks chooses (Autopilot, reading and sorting documents, finding receipts\n    in a connected mailbox, naming merchants on bank transactions).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, load-test, probe for vulnerabilities in or work around the limits of the Service\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://caribooks.com/llms.txt\n  x-probed: https://caribooks.com\n"
source_yaml_url: https://artifacts.apis.io/caribooks-com/ai-preferences/caribooks-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Peich Technologies Inc.'s own page on 2026-11-09.
synthetic: false
tags:
- Accounting
- Artificial Intelligence
- Integration
- QuickBooks
- Software-as-a-Service
---
