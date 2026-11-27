---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use a robot, spider or other device or process to monitor the activity on or copy pages from the Site, except in the operation or use of an internet “search engine”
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
    x-probed: https://landr.com
  train_ai:
    stance: conditional
    text: you give us the right to use your Qualifying Recordings as part of our AI datasets
  train_genai:
    stance: prohibited
    text: or for any form of Artificial Intelligence (AI) development, including but not limited to the generation, synthesis, or manipulation of audio, MIDI or any other related content
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: LANDR
provenance_date: '2026-11-09'
provider_name: LANDR
provider_slug: landr
slug: landr-ai-preferences
source_date: '2026-11-09'
source_filename: landr-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.landr.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LANDR\naid: landr\nurl: https://www.landr.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: you give us the right to use your Qualifying Recordings as part of our AI datasets\ntrain_genai:\n  stance: prohibited\n  text: or for any form of Artificial Intelligence (AI) development, including but not limited to the generation,\n    synthesis, or manipulation of audio, MIDI or any other related content\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use a robot,\
  \ spider or other device or process to monitor the activity on or copy pages from the Site, except\n    in the operation or use of an internet “search engine”\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://landr.com\n"
source_yaml_url: https://artifacts.apis.io/landr/ai-preferences/landr-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from LANDR's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Music
- Artificial Intelligence
- Audio
- Distribution
---
