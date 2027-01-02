---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not republish articles in full, scrape the site at scale, or use it to train models without written permission.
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
    llms_txt_url: https://cardvolume.com/llms.txt
    x-probed: https://cardvolume.com
  train_ai:
    stance: prohibited
    text: You may not republish articles in full, scrape the site at scale, or use it to train models without written permission.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CardVolume
provenance_date: '2026-11-09'
provider_name: CardVolume
provider_slug: cardvolume-com
slug: cardvolume-com-ai-preferences
source_date: '2026-11-09'
source_filename: cardvolume-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cardvolume.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CardVolume\naid: cardvolume-com\nurl: https://cardvolume.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not republish articles in full, scrape the site at scale, or use it to train models without written\n    permission.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not republish articles in full, scrape the site at scale, or use it to train models without written\n    permission.\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cardvolume.com/llms.txt\n  x-probed: https://cardvolume.com\n"
source_yaml_url: https://artifacts.apis.io/cardvolume-com/ai-preferences/cardvolume-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from CardVolume's own page on 2026-11-09.
synthetic: false
tags:
- Card Volume
- Trading Cards
- Collectibles
- Market Data
---
