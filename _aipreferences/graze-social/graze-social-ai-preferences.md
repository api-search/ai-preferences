---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Graze uses artificial intelligence, machine learning, and related technologies (“ AI Technology ”) to categorize and process data as part of the Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://graze.social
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
name: Graze Social
provenance_date: '2026-11-09'
provider_name: Graze Social
provider_slug: graze-social
slug: graze-social-ai-preferences
source_date: '2026-11-09'
source_filename: graze-social-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.graze.social/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Graze Social\naid: graze-social\nurl: https://www.graze.social/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Graze uses artificial intelligence, machine learning, and related technologies (“ AI Technology ”) to categorize\n    and process data as part of the Services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://graze.social\n"
source_yaml_url: https://artifacts.apis.io/graze-social/ai-preferences/graze-social-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Graze Social's own page on 2026-11-09.
synthetic: false
tags:
- Social
- Feed Builder
- Bluesky
- Software-as-a-Service
---
