---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated means, including spiders, robots, crawlers, or the like to download, extract or otherwise gather data from any Castos network or database.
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
    content_signals: true
    llms_txt_url: https://castos.com/llms.txt
    x-probed: https://castos.com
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
name: Castos
provenance_date: '2026-11-09'
provider_name: Castos
provider_slug: castos
slug: castos-ai-preferences
source_date: '2026-11-09'
source_filename: castos-ai-preferences.yml
source_heading: AI Preferences
source_page: https://castos.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Castos\naid: castos\nurl: https://castos.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated means, including spiders, robots, crawlers, or the like to download, extract or otherwise\n    gather data from any Castos network or database.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n\
  \  llms_txt_url: https://castos.com/llms.txt\n  x-probed: https://castos.com\n"
source_yaml_url: https://artifacts.apis.io/castos/ai-preferences/castos-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Castos's own page on 2026-11-09.
synthetic: false
tags:
- Podcasts
- Hosting
- Media
- Analytics
- Enterprise
---
