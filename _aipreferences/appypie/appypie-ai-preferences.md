---
claim_count: 2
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
    text: We send your instructions and related content to the AI providers on our sub-processor list, and we may change models.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.appypie.com/llms.txt
    x-probed: https://appypie.com
  train_ai:
    stance: prohibited
    text: We do not use your prompts, files or apps to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Appy Pie LLP
provenance_date: '2026-11-09'
provider_name: Appy Pie LLP
provider_slug: appypie
slug: appypie-ai-preferences
source_date: '2026-11-09'
source_filename: appypie-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.appypie.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Appy Pie LLP\naid: appypie\nurl: https://www.appypie.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: We do not use your prompts, files or apps to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We send your instructions and related content to the AI providers on our sub-processor list, and we may\n    change models.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.appypie.com/llms.txt\n  x-probed: https://appypie.com\n"
source_yaml_url: https://artifacts.apis.io/appypie/ai-preferences/appypie-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Appy Pie LLP's own page on 2026-11-09.
synthetic: false
tags:
- No-Code
- Artificial Intelligence
- App Builder
- Mobile App
- Web App
---
