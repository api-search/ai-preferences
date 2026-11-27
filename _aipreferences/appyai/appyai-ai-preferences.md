---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: not to engage in activity that is harmful to Company, including excess usage, bot or scraping behaviors, malicious software, technical attacks, prompt-based manipulation, and other off-platform abuses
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
    x-probed: https://appy.ai
  train_ai:
    stance: conditional
    text: Company will not use End User Data to train, fine-tune, adapt, or otherwise develop any machine learning or artificial intelligence model except as expressly permitted by Section 3.4 of the DPA.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Appyai
provenance_date: '2026-11-09'
provider_name: Appyai
provider_slug: appyai
slug: appyai-ai-preferences
source_date: '2026-11-09'
source_filename: appyai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://appy.ai/platform/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Appyai\naid: appyai\nurl: https://appy.ai/platform/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Company will not use End User Data to train, fine-tune, adapt, or otherwise develop any machine learning\n    or artificial intelligence model except as expressly permitted by Section 3.4 of the DPA.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: not to engage in activity that is harmful to Company, including excess\
  \ usage, bot or scraping behaviors,\n    malicious software, technical attacks, prompt-based manipulation, and other off-platform abuses\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://appy.ai\n"
source_yaml_url: https://artifacts.apis.io/appyai/ai-preferences/appyai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Appyai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Analytics
- Automation
- Machine Learning
---
