---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: To scrape, data mine, or otherwise extract data from the Services in bulk without express written consent.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: '"AI Features" means any feature of the Services that sends customer-submitted content to, retrieves information for, or receives output from a machine-learning or artificial-intelligence model or service'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://accurecord.io/llms.txt
    x-probed: https://accurecord.io
  train_ai:
    stance: conditional
    text: To use the Services to develop, train, benchmark, or improve any competing machine learning or AI model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Accurecord
provenance_date: '2026-11-09'
provider_name: Accurecord
provider_slug: accurecord-io
slug: accurecord-io-ai-preferences
source_date: '2026-11-09'
source_filename: accurecord-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://accurecord.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Accurecord\naid: accurecord-io\nurl: https://accurecord.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: To use the Services to develop, train, benchmark, or improve any competing machine learning or AI model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: '\"AI Features\" means any feature of the Services that sends customer-submitted content to, retrieves information\n    for, or receives output from a machine-learning or artificial-intelligence model or service'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ conditional\n  text: To scrape, data mine, or otherwise extract data from the Services in bulk without express written consent.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://accurecord.io/llms.txt\n  x-probed: https://accurecord.io\n"
source_yaml_url: https://artifacts.apis.io/accurecord-io/ai-preferences/accurecord-io-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Accurecord's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Artificial Intelligence
- Coding
---
