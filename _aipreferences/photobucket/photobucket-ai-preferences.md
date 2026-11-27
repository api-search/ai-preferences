---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automated device, process, or means, or any manual process, to access, monitor, harvest, scrape, or otherwise copy any material or information from the Services, without Photobucket's express prior written consent.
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
    x-probed: https://photobucket.com
  train_ai:
    stance: prohibited
    text: Photobucket will never use your photos or videos to train artificial intelligence.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Photobucket
provenance_date: '2026-11-10'
provider_name: Photobucket
provider_slug: photobucket
slug: photobucket-ai-preferences
source_date: '2026-11-10'
source_filename: photobucket-ai-preferences.yml
source_heading: AI Preferences
source_page: https://photobucket.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Photobucket\naid: photobucket\nurl: https://photobucket.com/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Photobucket will never use your photos or videos to train artificial intelligence.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automated device, process, or means, or any manual process, to access, monitor,\n    harvest, scrape, or otherwise copy any material or information from the\
  \ Services, without Photobucket's express\n    prior written consent.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://photobucket.com\n"
source_yaml_url: https://artifacts.apis.io/photobucket/ai-preferences/photobucket-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Photobucket's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Photo Sharing
- Image Hosting
- Video Sharing
- Cloud Storage
- Media
---
