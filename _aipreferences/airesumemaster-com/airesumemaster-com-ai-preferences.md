---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may not use the integration to place automated load on the Service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: lets an AI assistant such as Claude read and edit the resumes in your account on your instruction. You enable it yourself
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://airesumemaster.com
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
name: AI Resume Master
provenance_date: '2026-11-09'
provider_name: AI Resume Master
provider_slug: airesumemaster-com
slug: airesumemaster-com-ai-preferences
source_date: '2026-11-09'
source_filename: airesumemaster-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://airesumemaster.com/en/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AI Resume Master\naid: airesumemaster-com\nurl: https://airesumemaster.com/en/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: lets an AI assistant such as Claude read and edit the resumes in your account on your instruction. You enable\n    it yourself\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You may not use the integration to place automated load on the Service\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://airesumemaster.com\n"
source_yaml_url: https://artifacts.apis.io/airesumemaster-com/ai-preferences/airesumemaster-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from AI Resume Master's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Resume
- Builder
- AI-Resume
- Job Search
---
