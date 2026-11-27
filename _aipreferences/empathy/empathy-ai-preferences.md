---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use other manual or automatic device, process or method to access the Apps or the Site and retrieve, index and/or data-mine information
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: The Loss Support App may also offer, in certain applicable territories, an AI-powered chat-based search experience
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.empathy.com
  train_ai:
    stance: prohibited
    text: User data processed through AI Features is not used for any model training.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Empathy
provenance_date: '2026-11-09'
provider_name: Empathy
provider_slug: empathy
slug: empathy-ai-preferences
source_date: '2026-11-09'
source_filename: empathy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.empathy.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Empathy\naid: empathy\nurl: https://www.empathy.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: User data processed through AI Features is not used for any model training.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: The Loss Support App may also offer, in certain applicable territories, an AI-powered chat-based search\n    experience\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use other manual or automatic device, process or method to access the Apps or\
  \ the Site and retrieve, index\n    and/or data-mine information\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.empathy.com\n"
source_yaml_url: https://artifacts.apis.io/empathy/ai-preferences/empathy-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Empathy's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Estate Planning
- Grief Support
- Insurance
- Wealth Management
- Employee Benefits
- Bereavement
- Financial Services
---
