---
claim_count: 3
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
    text: Your Content may be sent to those providers solely to generate documentation for you.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://codesummary.io/llms.txt
    x-probed: https://codesummary.io
  train_ai:
    stance: prohibited
    text: We do not use Your Content to train our models, and the third-party AI providers we use are contractually prohibited from using Your Content to train or improve their models.
  train_genai:
    stance: prohibited
    text: Your Content is processed to deliver the Services, not to build general-purpose models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Code Summary
provenance_date: '2026-11-09'
provider_name: Code Summary
provider_slug: codesummary
slug: codesummary-ai-preferences
source_date: '2026-11-09'
source_filename: codesummary-ai-preferences.yml
source_heading: AI Preferences
source_page: https://codesummary.io/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Code Summary\naid: codesummary\nurl: https://codesummary.io/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Your Content to train our models, and the third-party AI providers we use are contractually\n    prohibited from using Your Content to train or improve their models.\ntrain_genai:\n  stance: prohibited\n  text: Your Content is processed to deliver the Services, not to build general-purpose models.\nai_use:\n  stance: allowed\n  text: Your Content may be sent to those providers solely to generate documentation for you.\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://codesummary.io/llms.txt\n  x-probed: https://codesummary.io\n"
source_yaml_url: https://artifacts.apis.io/codesummary/ai-preferences/codesummary-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Code Summary's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Documentation
- Artificial Intelligence
- Knowledge
- Platform
---
