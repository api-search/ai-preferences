---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated Processing must use only the interfaces (API endpoints) designated by Iframely for such processing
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
    content_signals: true
    llms_txt_url: https://iframely.com/llms.txt
    x-probed: https://iframely.com
  train_ai:
    stance: conditional
    text: Any access to or processing of such content in connection with AI Systems is permitted only as a limited, purpose-bound use as described in the Automated Processing Terms
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Iframely
provenance_date: '2026-11-09'
provider_name: Iframely
provider_slug: iframely
slug: iframely-ai-preferences
source_date: '2026-11-09'
source_filename: iframely-ai-preferences.yml
source_heading: AI Preferences
source_page: https://iframely.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Iframely\naid: iframely\nurl: https://iframely.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Any access to or processing of such content in connection with AI Systems is permitted only as a limited,\n    purpose-bound use as described in the Automated Processing Terms\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Automated Processing must use only the interfaces (API endpoints) designated by Iframely for such processing\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://iframely.com/llms.txt\n  x-probed: https://iframely.com\n"
source_yaml_url: https://artifacts.apis.io/iframely/ai-preferences/iframely-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Iframely's own page on 2026-11-09.
synthetic: false
tags:
- Embed
- Media
- URLs
- Content
---
