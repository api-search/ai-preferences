---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engaging in any data mining, data harvesting, data extracting or any other similar tools or techniques (including without limitation, browsers, spiders, robots, avatars or intelligent agents) to harvest, extract, or collect any information from the Content or our Platform
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Unless you opt out in the Cradlewise App’s ‘Allow Data Uploads’ Setting, event-based audio-less video-clips from the crib, event-based audio spectrograms for cry detection, images of the area inside the crib and depth sensor point clouds collected through your use of the Cradlewise crib, Apps, and any other Cradlewise Products or Services shall be accessed, used, and stored by Cradlewise
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://cradlewise.com/llms.txt
    x-probed: https://cradlewise.com
  train_ai:
    stance: conditional
    text: Cradlewise uses data obtained from your crib for various purposes, as set forth in the Privacy Policy, including to train our AI model to create software updates specific to your baby’s needs.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cradlewise
provenance_date: '2026-11-09'
provider_name: Cradlewise
provider_slug: cradlewise
slug: cradlewise-ai-preferences
source_date: '2026-11-09'
source_filename: cradlewise-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cradlewise.com/en-US/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cradlewise\naid: cradlewise\nurl: https://cradlewise.com/en-US/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Cradlewise uses data obtained from your crib for various purposes, as set forth in the Privacy Policy, including\n    to train our AI model to create software updates specific to your baby’s needs.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Unless you opt out in the Cradlewise App’s ‘Allow Data Uploads’ Setting, event-based audio-less video-clips\n    from the crib, event-based audio spectrograms for cry detection,\
  \ images of the area inside the crib and depth\n    sensor point clouds collected through your use of the Cradlewise crib, Apps, and any other Cradlewise Products\n    or Services shall be accessed, used, and stored by Cradlewise\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Engaging in any data mining, data harvesting, data extracting or any other similar tools or techniques (including\n    without limitation, browsers, spiders, robots, avatars or intelligent agents) to harvest, extract, or collect\n    any information from the Content or our Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cradlewise.com/llms.txt\n  x-probed: https://cradlewise.com\n"
source_yaml_url: https://artifacts.apis.io/cradlewise/ai-preferences/cradlewise-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Cradlewise's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Baby
- Smart Home
- IoT
- Parenting
---
