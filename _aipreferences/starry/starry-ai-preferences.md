---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any systems or means, automated or otherwise, to access, acquire, copy, scrape, harvest, or monitor any part of the Site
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
    llms_txt_url: https://starry.com/llms.txt
    x-probed: https://starry.com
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
name: Starry
provenance_date: '2026-11-10'
provider_name: Starry
provider_slug: starry
slug: starry-ai-preferences
source_date: '2026-11-10'
source_filename: starry-ai-preferences.yml
source_heading: AI Preferences
source_page: https://starry.com/legal/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Starry\naid: starry\nurl: https://starry.com/legal/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any systems or means, automated or otherwise, to access, acquire, copy, scrape, harvest, or monitor\n    any part of the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://starry.com/llms.txt\n\
  \  x-probed: https://starry.com\n"
source_yaml_url: https://artifacts.apis.io/starry/ai-preferences/starry-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Starry's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Internet Service Provider
- Broadband
- Fixed Wireless
- Telecommunications
- Networking
- Consumer Internet
- Millimeter Wave
---
