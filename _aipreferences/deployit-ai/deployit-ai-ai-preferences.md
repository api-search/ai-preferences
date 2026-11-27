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
    llms_txt_url: https://deployit.ai/llms.txt
    x-probed: https://deployit.ai
  train_ai:
    stance: prohibited
    text: We never train AI models on your source code or on the content of your repositories — on any plan, for any customer, without exception.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: deployit-ai
provenance_date: '2026-11-09'
provider_name: deployit-ai
provider_slug: deployit-ai
slug: deployit-ai-ai-preferences
source_date: '2026-11-09'
source_filename: deployit-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://deployit.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: deployit-ai\naid: deployit-ai\nurl: https://deployit.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We never train AI models on your source code or on the content of your repositories — on any plan, for any\n    customer, without exception.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://deployit.ai/llms.txt\n  x-probed: https://deployit.ai\n"
source_yaml_url: https://artifacts.apis.io/deployit-ai/ai-preferences/deployit-ai-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from deployit-ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- DevOps
- Analytics
- Dashboards
---
