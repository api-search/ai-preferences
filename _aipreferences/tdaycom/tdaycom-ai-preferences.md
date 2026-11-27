---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: You must not create accounts or start free trials by automated means
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: To provide the Services, we send these providers the data a task needs, which may include your User Content, your brand details, the prompts and instructions you give us, and the content of any repository you connect.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://tday.com/llms.txt
    x-probed: https://tday.com
  train_ai:
    stance: conditional
    text: We use these providers on terms that do not allow them to train their models on what we send, and where a provider offers that as a setting we turn it on.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Tdaycom
provenance_date: '2026-11-10'
provider_name: Tdaycom
provider_slug: tdaycom
slug: tdaycom-ai-preferences
source_date: '2026-11-10'
source_filename: tdaycom-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tday.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tdaycom\naid: tdaycom\nurl: https://tday.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We use these providers on terms that do not allow them to train their models on what we send, and where\n    a provider offers that as a setting we turn it on.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: To provide the Services, we send these providers the data a task needs, which may include your User Content,\n    your brand details, the prompts and instructions you give us, and the content of any repository you connect.\nagent_onboarding:\n\
  \  stance: prohibited\n  text: You must not create accounts or start free trials by automated means\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://tday.com/llms.txt\n  x-probed: https://tday.com\n"
source_yaml_url: https://artifacts.apis.io/tdaycom/ai-preferences/tdaycom-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
summary_line: 3 quoted statements, read from Tdaycom's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Marketing
- Artificial Intelligence
- Content Generation
- Design
- Video
- Social Media
- Developer Tools
- MCP
- Agents
- Y Combinator
---
