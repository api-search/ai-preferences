---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (b) access or attempt to access the Service by any means other than through the interface that is provided to you by echo3D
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
    llms_txt_url: https://www.echo3d.com/llms.txt
    x-probed: https://www.echo3d.com
  train_ai:
    stance: prohibited
    text: or to train generative AI models aimed at identifying patterns in sets of data, or generate data or content, without echo3D’s prior written consent.
  train_genai:
    stance: prohibited
    text: or to train generative AI models aimed at identifying patterns in sets of data, or generate data or content, without echo3D’s prior written consent.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: echo3D
provenance_date: '2026-11-09'
provider_name: echo3D
provider_slug: echo3d
slug: echo3d-ai-preferences
source_date: '2026-11-09'
source_filename: echo3d-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.echo3d.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: echo3D\naid: echo3d\nurl: https://www.echo3d.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: or to train generative AI models aimed at identifying patterns in sets of data, or generate data or content,\n    without echo3D’s prior written consent.\ntrain_genai:\n  stance: prohibited\n  text: or to train generative AI models aimed at identifying patterns in sets of data, or generate data or content,\n    without echo3D’s prior written consent.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: (b) access or attempt to access the Service by any means other than through the interface that is provided\n    to you by echo3D\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.echo3d.com/llms.txt\n  x-probed: https://www.echo3d.com\n"
source_yaml_url: https://artifacts.apis.io/echo3d/ai-preferences/echo3d-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from echo3D's own page on 2026-11-09.
synthetic: false
tags:
- Company
- 3D
- Augmented Reality
- Virtual Reality
- Digital Asset Management
- 3D Models
- Content Delivery
- Developer Tools
- SDK
- WebAR
---
