---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to access or attempt to access the Services using automated means including through scripts and crawlers.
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
    llms_txt_url: null
    x-probed: https://www.ribose.com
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
name: Ribose Inc.
provenance_date: '2026-11-10'
provider_name: Ribose Inc.
provider_slug: ribose-inc
slug: ribose-inc-ai-preferences
source_date: '2026-11-10'
source_filename: ribose-inc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ribose.com/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ribose Inc.\naid: ribose-inc\nurl: https://www.ribose.com/tos/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to access or attempt to access the Services using automated means including through scripts\n    and crawlers.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://www.ribose.com\n"
source_yaml_url: https://artifacts.apis.io/ribose-inc/ai-preferences/ribose-inc-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Ribose Inc.'s own page on 2026-11-10.
synthetic: false
tags:
- Company
- Standards
- Open Source
- Collaboration
- Infrastructure
---
