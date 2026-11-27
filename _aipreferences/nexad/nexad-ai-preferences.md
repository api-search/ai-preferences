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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://nex.ad
  train_ai:
    stance: conditional
    text: Soku may use eligible Customer Data for subsection (d), and may use Usage Data, Feedback that contains no Customer Data, Anonymous Aggregate Service Data, and qualifying synthetic data as described above.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Nexad
provenance_date: '2026-11-10'
provider_name: Nexad
provider_slug: nexad
slug: nexad-ai-preferences
source_date: '2026-11-10'
source_filename: nexad-ai-preferences.yml
source_heading: AI Preferences
source_page: https://soku.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nexad\naid: nexad\nurl: https://soku.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Soku may use eligible Customer Data for subsection (d), and may use Usage Data, Feedback that contains no\n    Customer Data, Anonymous Aggregate Service Data, and qualifying synthetic data as described above.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://nex.ad\n"
source_yaml_url: https://artifacts.apis.io/nexad/ai-preferences/nexad-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Nexad's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Advertising
- Marketing
- Marketing Automation
- Contextual Advertising
- Mobile SDK
- Agents
---
