---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Member agrees not to access EarthCam by any means other than through the interface that is provided by EarthCam for use in accessing EarthCam.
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
    x-probed: https://earthcam.com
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
name: EarthCam
provenance_date: '2026-11-09'
provider_name: EarthCam
provider_slug: earthcam
slug: earthcam-ai-preferences
source_date: '2026-11-09'
source_filename: earthcam-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.earthcam.com/company/tos.php
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: EarthCam\naid: earthcam\nurl: https://www.earthcam.com/company/tos.php\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Member agrees not to access EarthCam by any means other than through the interface that is provided by EarthCam\n    for use in accessing EarthCam.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://earthcam.com\n"
source_yaml_url: https://artifacts.apis.io/earthcam/ai-preferences/earthcam-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from EarthCam's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Webcam
- Construction
- visual-data
- Artificial Intelligence
---
