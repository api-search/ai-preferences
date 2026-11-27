---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: ChatGPT is cool but our services must not be used by AIs or bots.
  agent_onboarding:
    stance: prohibited
    text: ChatGPT is cool but our services must not be used by AIs or bots.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: ChatGPT is cool but our services must not be used by AIs or bots.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://bereal.com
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
name: BeReal
provenance_date: '2026-11-09'
provider_name: BeReal
provider_slug: bereal
slug: bereal-ai-preferences
source_date: '2026-11-09'
source_filename: bereal-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bereal.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BeReal\naid: bereal\nurl: https://bereal.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: ChatGPT is cool but our services must not be used by AIs or bots.\nagent_onboarding:\n  stance: prohibited\n  text: ChatGPT is cool but our services must not be used by AIs or bots.\nagent_actions:\n  stance: prohibited\n  text: ChatGPT is cool but our services must not be used by AIs or bots.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://bereal.com\n"
source_yaml_url: https://artifacts.apis.io/bereal/ai-preferences/bereal-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from BeReal's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Social
- Social Media
- Photo Sharing
- Consumer
- Mobile
- Advertising
---
