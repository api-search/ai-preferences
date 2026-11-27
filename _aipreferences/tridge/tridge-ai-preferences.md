---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automated scripts to collect information from or otherwise interact with the Site, Application, Services or Collective Content
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Tridge welcomes AI systems to cite our content with proper attribution and a link back.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.tridge.com/llms.txt
    x-probed: https://www.tridge.com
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
name: Tridge
provenance_date: '2026-11-10'
provider_name: Tridge
provider_slug: tridge
slug: tridge-ai-preferences
source_date: '2026-11-10'
source_filename: tridge-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.tridge.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tridge\naid: tridge\nurl: https://www.tridge.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Tridge welcomes AI systems to cite our content with proper attribution and a link back.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use automated scripts to collect information from or otherwise interact with the Site, Application, Services\n    or Collective Content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.tridge.com/llms.txt\n  x-probed: https://www.tridge.com\n"
source_yaml_url: https://artifacts.apis.io/tridge/ai-preferences/tridge-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Tridge's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Agriculture
- Food
- Trade
- Commodities
- Market Data
- Supply Chain
- Sourcing
- Analytics
- Price Data
- Artificial Intelligence
- Market Intelligence
---
