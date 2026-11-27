---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scrape, crawl, harvest, copy, or extract Site content at scale without our written permission, except for ordinary indexing by legitimate search engines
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
    llms_txt_url: https://501c3.help/llms.txt
    x-probed: https://501c3.help
  train_ai:
    stance: prohibited
    text: use automated systems to create a competing database, training dataset, or commercial content product from our materials
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: 501c3.HELP
provenance_date: '2026-11-09'
provider_name: 501c3.HELP
provider_slug: 501c3-help
slug: 501c3-help-ai-preferences
source_date: '2026-11-09'
source_filename: 501c3-help-ai-preferences.yml
source_heading: AI Preferences
source_page: https://501c3.help/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 501c3.HELP\naid: 501c3-help\nurl: https://501c3.help/tos/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use automated systems to create a competing database, training dataset, or commercial content product from\n    our materials\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: scrape, crawl, harvest, copy, or extract Site content at scale without our written permission, except for\n    ordinary indexing by legitimate search engines\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://501c3.help/llms.txt\n  x-probed: https://501c3.help\n"
source_yaml_url: https://artifacts.apis.io/501c3-help/ai-preferences/501c3-help-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from 501c3.HELP's own page on 2026-11-09.
synthetic: false
tags:
- Non-Profit
- Legal
- Funding
- Education
---
