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
    stance: conditional
    text: When you use these features, your data may be processed by third-party AI providers solely for the purpose of delivering the requested function.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://buildforever.com
  train_ai:
    stance: prohibited
    text: Your User Content is not used to train generalized AI models.
  train_genai:
    stance: prohibited
    text: We do not use your User Content to train large language models, and we do not sell your data to advertisers.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Buildforever
provenance_date: '2026-11-09'
provider_name: Buildforever
provider_slug: buildforever
slug: buildforever-ai-preferences
source_date: '2026-11-09'
source_filename: buildforever-ai-preferences.yml
source_heading: AI Preferences
source_page: https://extra.email/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Buildforever\naid: buildforever\nurl: https://extra.email/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Your User Content is not used to train generalized AI models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your User Content to train large language models, and we do not sell your data to advertisers.\nai_use:\n  stance: conditional\n  text: When you use these features, your data may be processed by third-party AI providers solely for the purpose\n    of delivering the requested function.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://buildforever.com\n"
source_yaml_url: https://artifacts.apis.io/buildforever/ai-preferences/buildforever-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Buildforever's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Email
- Consumer
- Productivity
- Gmail
- iOS
---
