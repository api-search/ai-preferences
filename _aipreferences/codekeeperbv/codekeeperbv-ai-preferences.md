---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: will not make any automated use of the Service (such as through scripts, data mining, robots, screen scraping, or similar data gathering and extraction tools)
  agent_onboarding:
    stance: prohibited
    text: You must not create accounts with the Service through unauthorized means, including but not limited to, by using an automated device, script, bot, spider, crawler or scraper.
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
    llms_txt_url: https://codekeeper.co/llms.txt
    x-probed: https://codekeeper.co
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
name: Codekeeperbv
provenance_date: '2026-11-09'
provider_name: Codekeeperbv
provider_slug: codekeeperbv
slug: codekeeperbv-ai-preferences
source_date: '2026-11-09'
source_filename: codekeeperbv-ai-preferences.yml
source_heading: AI Preferences
source_page: https://codekeeper.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Codekeeperbv\naid: codekeeperbv\nurl: https://codekeeper.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You must not create accounts with the Service through unauthorized means, including but not limited to,\n    by using an automated device, script, bot, spider, crawler or scraper.\nagent_actions:\n  stance: prohibited\n  text: will not make any automated use of the Service (such as through scripts, data mining, robots, screen scraping,\n\
  \    or similar data gathering and extraction tools)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://codekeeper.co/llms.txt\n  x-probed: https://codekeeper.co\n"
source_yaml_url: https://artifacts.apis.io/codekeeperbv/ai-preferences/codekeeperbv-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Codekeeperbv's own page on 2026-11-09.
synthetic: false
tags:
- Software Escrow
- Continuity
- Software-as-a-Service
- Backup
- Artificial Intelligence
- Compliance
- Vendor Risk
---
