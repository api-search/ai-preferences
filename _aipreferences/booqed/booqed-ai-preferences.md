---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any non-BOOQED automation code in relation to the BOOQED Platform, Services or Content (including any “bot” or “spider”)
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
    llms_txt_url: null
    x-probed: https://www.booqed.com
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
name: Booqed
provenance_date: '2026-11-09'
provider_name: Booqed
provider_slug: booqed
slug: booqed-ai-preferences
source_date: '2026-11-09'
source_filename: booqed-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.booqed.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Booqed\naid: booqed\nurl: https://www.booqed.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any non-BOOQED automation code in relation to the BOOQED Platform, Services or Content (including any\n    “bot” or “spider”)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n\
  \  x-probed: https://www.booqed.com\n"
source_yaml_url: https://artifacts.apis.io/booqed/ai-preferences/booqed-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Booqed's own page on 2026-11-09.
synthetic: false
tags:
- Company
- PropTech
- Workspace Booking
- Smart Office
- Space Management
- Co-Working
- Meeting Rooms
- Real Estate
- Hardware
---
