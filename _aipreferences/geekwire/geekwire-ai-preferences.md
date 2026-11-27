---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using a robot, spider, or other automatic device, or manual process to monitor or copy any part of the Service without prior written permission
  agent_onboarding:
    stance: prohibited
    text: creating user accounts using any automated means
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
    x-probed: https://www.geekwire.com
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
name: GeekWire
provenance_date: '2026-11-09'
provider_name: GeekWire
provider_slug: geekwire
slug: geekwire-ai-preferences
source_date: '2026-11-09'
source_filename: geekwire-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.geekwire.com/termsofuse/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: GeekWire\naid: geekwire\nurl: https://www.geekwire.com/termsofuse/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts using any automated means\nagent_actions:\n  stance: prohibited\n  text: using a robot, spider, or other automatic device, or manual process to monitor or copy any part of the Service\n    without prior written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.geekwire.com\n"
source_yaml_url: https://artifacts.apis.io/geekwire/ai-preferences/geekwire-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from GeekWire's own page on 2026-11-09.
synthetic: false
tags:
- Media
- Startups
- Technology News
---
