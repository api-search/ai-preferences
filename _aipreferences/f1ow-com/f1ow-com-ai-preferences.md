---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape the service systematically for bulk extraction beyond your own use.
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
    llms_txt_url: https://www.f1ow.com/llms.txt
    x-probed: https://www.f1ow.com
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
name: f1ow
provenance_date: '2026-11-09'
provider_name: f1ow
provider_slug: f1ow-com
slug: f1ow-com-ai-preferences
source_date: '2026-11-09'
source_filename: f1ow-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.f1ow.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: f1ow\naid: f1ow-com\nurl: https://www.f1ow.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape the service systematically for bulk extraction beyond your own use.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.f1ow.com/llms.txt\n  x-probed: https://www.f1ow.com\n"
source_yaml_url: https://artifacts.apis.io/f1ow-com/ai-preferences/f1ow-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from f1ow's own page on 2026-11-09.
synthetic: false
tags:
- Cryptocurrency
- Market Data
- Finance
- MCP
---
