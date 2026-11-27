---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use any software, device, bot, automatic means, or manual process to access our Services or copy any of our Services’ content in any manner that adversely affects our operation of the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Our Services may provide certain AI-based functionalities, including (but not limited to) functionalities that use AI to respond to the reviews transmitted and otherwise published using our Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://localimpact.com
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
name: LocalImpact
provenance_date: '2026-11-09'
provider_name: LocalImpact
provider_slug: localimpact
slug: localimpact-ai-preferences
source_date: '2026-11-09'
source_filename: localimpact-ai-preferences.yml
source_heading: AI Preferences
source_page: https://localimpact.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LocalImpact\naid: localimpact\nurl: https://localimpact.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Our Services may provide certain AI-based functionalities, including (but not limited to) functionalities\n    that use AI to respond to the reviews transmitted and otherwise published using our Services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use any software, device, bot, automatic means, or manual process to access our Services\
  \ or copy any of\n    our Services’ content in any manner that adversely affects our operation of the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://localimpact.com\n"
source_yaml_url: https://artifacts.apis.io/localimpact/ai-preferences/localimpact-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from LocalImpact's own page on 2026-11-09.
synthetic: false
tags:
- Review
- Software-as-a-Service
- Local Business
- Reputation
- Software
---
