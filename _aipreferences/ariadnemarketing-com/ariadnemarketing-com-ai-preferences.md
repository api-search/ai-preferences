---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, copy, or resell any part of the Ariadne platform or its generated output at scale
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: specifically, to pass it to our AI models to generate your content.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://ariadnemarketing.com/llms.txt
    x-probed: https://ariadnemarketing.com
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
name: Ariadne
provenance_date: '2026-11-09'
provider_name: Ariadne
provider_slug: ariadnemarketing-com
slug: ariadnemarketing-com-ai-preferences
source_date: '2026-11-09'
source_filename: ariadnemarketing-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ariadnemarketing.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ariadne\naid: ariadnemarketing-com\nurl: https://ariadnemarketing.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: specifically, to pass it to our AI models to generate your content.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, copy, or resell any part of the Ariadne platform or its generated output at scale\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://ariadnemarketing.com/llms.txt\n  x-probed: https://ariadnemarketing.com\n"
source_yaml_url: https://artifacts.apis.io/ariadnemarketing-com/ai-preferences/ariadnemarketing-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Ariadne's own page on 2026-11-09.
synthetic: false
tags:
- Marketing
- Therapists
- Small Business
- Automation
- Content
---
