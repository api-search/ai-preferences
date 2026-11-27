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
    stance: conditional
    text: Customer acknowledges that the Services may use artificial intelligence and machine learning technologies, and that Outputs may be inaccurate, incomplete, or unsuitable for Customer’s intended purposes.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://usegitai.com
  train_ai:
    stance: prohibited
    text: Git AI does not use Customer Data, Outputs, or any data derived from either of them (including Aggregated and De-identified Data) to train, fine-tune, develop, or improve any artificial intelligence or machine learning model, and will not do so except with Customer’s express prior written authorization.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Git AI
provenance_date: '2026-11-09'
provider_name: Git AI
provider_slug: git-ai
slug: git-ai-ai-preferences
source_date: '2026-11-09'
source_filename: git-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://usegitai.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Git AI\naid: git-ai\nurl: https://usegitai.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Git AI does not use Customer Data, Outputs, or any data derived from either of them (including Aggregated\n    and De-identified Data) to train, fine-tune, develop, or improve any artificial intelligence or machine learning\n    model, and will not do so except with Customer’s express prior written authorization.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Customer acknowledges that the Services may use artificial intelligence and\
  \ machine learning technologies,\n    and that Outputs may be inaccurate, incomplete, or unsuitable for Customer’s intended purposes.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://usegitai.com\n"
source_yaml_url: https://artifacts.apis.io/git-ai/ai-preferences/git-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Git AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Version Control
- DevOps
- Code Review
- Automation
---
