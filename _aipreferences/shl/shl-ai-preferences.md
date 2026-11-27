---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any robot, spider, scraper or other automated means to access the Site or any SHL Systems without SHL’s express written permission.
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
    llms_txt_url: https://www.shl.com:443/llms.txt
    x-probed: https://shl.com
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
name: SHL
provenance_date: '2026-11-10'
provider_name: SHL
provider_slug: shl
slug: shl-ai-preferences
source_date: '2026-11-10'
source_filename: shl-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.shl.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SHL\naid: shl\nurl: https://www.shl.com/legal/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any robot, spider, scraper or other automated means to access the Site or any SHL Systems without SHL’s\n    express written permission.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://www.shl.com:443/llms.txt\n  x-probed: https://shl.com\n"
source_yaml_url: https://artifacts.apis.io/shl/ai-preferences/shl-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from SHL's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Talent Assessment
- People Science
- HR Technology
- Workforce Analytics
---
