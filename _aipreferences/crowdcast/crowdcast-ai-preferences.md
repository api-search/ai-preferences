---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like)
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
    x-probed: https://www.crowdcast.io
  train_ai:
    stance: conditional
    text: Crowdcast affirms that it does not utilize audio, video, or chat content from your events for the purpose of training AI models, irrespective of whether the event is public or unlisted.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Crowdcast
provenance_date: '2026-11-09'
provider_name: Crowdcast
provider_slug: crowdcast
slug: crowdcast-ai-preferences
source_date: '2026-11-09'
source_filename: crowdcast-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.crowdcast.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Crowdcast\naid: crowdcast\nurl: https://www.crowdcast.io/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Crowdcast affirms that it does not utilize audio, video, or chat content from your events for the purpose\n    of training AI models, irrespective of whether the event is public or unlisted.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using any engine, software, tool, agent, device or mechanism (including spiders, robots,\
  \ crawlers, data\n    mining tools or the like)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.crowdcast.io\n"
source_yaml_url: https://artifacts.apis.io/crowdcast/ai-preferences/crowdcast-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Crowdcast's own page on 2026-11-09.
synthetic: false
tags:
- Video
- Live Streaming
- Webinars
- Community
- Software-as-a-Service
---
