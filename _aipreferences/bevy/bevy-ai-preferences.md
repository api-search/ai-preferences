---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access, search or create accounts for Bevy by any means other than our publicly supported interfaces (e.g. “scraping” or creating accounts in bulk);
  agent_onboarding:
    stance: conditional
    text: Access, search or create accounts for Bevy by any means other than our publicly supported interfaces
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
    llms_txt_url: https://bevy.com/llms.txt
    x-probed: https://www.bevy.com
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
name: Bevy
provenance_date: '2026-11-09'
provider_name: Bevy
provider_slug: bevy
slug: bevy-ai-preferences
source_date: '2026-11-09'
source_filename: bevy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bevy.com/b/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bevy\naid: bevy\nurl: https://bevy.com/b/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Access, search or create accounts for Bevy by any means other than our publicly supported interfaces\nagent_actions:\n  stance: prohibited\n  text: Access, search or create accounts for Bevy by any means other than our publicly supported interfaces (e.g.\n    “scraping” or creating accounts in bulk);\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bevy.com/llms.txt\n  x-probed: https://www.bevy.com\n"
source_yaml_url: https://artifacts.apis.io/bevy/ai-preferences/bevy-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Bevy's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Enterprise
- Community
- Community Management
- Event
- Engagement
- Analytics
- Software-as-a-Service
---
