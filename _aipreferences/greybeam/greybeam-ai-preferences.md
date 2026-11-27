---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access the Services through automated means, or use any robot, scraper, data-mining tool, or similar software, other than through interfaces or integrations we make available for that purpose.
  agent_onboarding:
    stance: prohibited
    text: Make any unauthorized use of the Services, including harvesting account identifiers, or creating accounts by automated means or under false pretenses.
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
    llms_txt_url: https://www.greybeam.ai/llms.txt
    x-probed: https://www.greybeam.ai
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: (but not to train artificial intelligence or machine learning models)
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Greybeam
provenance_date: '2026-11-09'
provider_name: Greybeam
provider_slug: greybeam
slug: greybeam-ai-preferences
source_date: '2026-11-09'
source_filename: greybeam-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.greybeam.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Greybeam\naid: greybeam\nurl: https://www.greybeam.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: (but not to train artificial intelligence or machine learning models)\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Make any unauthorized use of the Services, including harvesting account identifiers, or creating accounts\n    by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: Access the Services through automated means, or use any robot, scraper,\
  \ data-mining tool, or similar software,\n    other than through interfaces or integrations we make available for that purpose.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.greybeam.ai/llms.txt\n  x-probed: https://www.greybeam.ai\n"
source_yaml_url: https://artifacts.apis.io/greybeam/ai-preferences/greybeam-ai-preferences.yml
stated_fields:
- train_genai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Greybeam's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Snowflake
- DuckDB
- Cost Optimization
- Data Engineering
---
