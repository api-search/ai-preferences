---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Automated use is permitted subject to these Terms.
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
    llms_txt_url: https://powerline.ai/llms.txt
    x-probed: https://powerline.ai
  train_ai:
    stance: prohibited
    text: We do not use your Content to train machine-learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: powerline-ai
provenance_date: '2026-11-10'
provider_name: powerline-ai
provider_slug: powerline-ai
slug: powerline-ai-ai-preferences
source_date: '2026-11-10'
source_filename: powerline-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://powerline.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: powerline-ai\naid: powerline-ai\nurl: https://powerline.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your Content to train machine-learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Automated use is permitted subject to these Terms.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://powerline.ai/llms.txt\n\
  \  x-probed: https://powerline.ai\n"
source_yaml_url: https://artifacts.apis.io/powerline-ai/ai-preferences/powerline-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from powerline-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Automation
- Email
- Productivity
---
