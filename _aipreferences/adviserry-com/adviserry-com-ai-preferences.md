---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Abuse the Service through excessive API requests, automated scraping, or attempts to overload our systems.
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
    llms_txt_url: https://adviserry.com/llms.txt
    x-probed: https://adviserry.com
  train_ai:
    stance: prohibited
    text: Use the Service or its data to train competing AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Adviserry
provenance_date: '2026-11-09'
provider_name: Adviserry
provider_slug: adviserry-com
slug: adviserry-com-ai-preferences
source_date: '2026-11-09'
source_filename: adviserry-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://adviserry.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Adviserry\naid: adviserry-com\nurl: https://adviserry.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the Service or its data to train competing AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Abuse the Service through excessive API requests, automated scraping, or attempts to overload our systems.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://adviserry.com/llms.txt\n  x-probed: https://adviserry.com\n"
source_yaml_url: https://artifacts.apis.io/adviserry-com/ai-preferences/adviserry-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Adviserry's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Advisory
- Newsletters
- Knowledge Base
- Productivity
- Automation
---
