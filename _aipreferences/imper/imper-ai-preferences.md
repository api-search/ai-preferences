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
    text: Imper may process any AI Input solely for the purpose of generating the corresponding AI Output
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://imper.ai/llms.txt
    x-probed: https://imper.ai
  train_ai:
    stance: prohibited
    text: shall not use AI Input or AI Output for any other purpose, including for training, refinement, or improvement of any AI models.
  train_genai:
    stance: prohibited
    text: shall not use AI Input or AI Output for any other purpose, including for training, refinement, or improvement of any AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Imper
provenance_date: '2026-11-09'
provider_name: Imper
provider_slug: imper
slug: imper-ai-preferences
source_date: '2026-11-09'
source_filename: imper-ai-preferences.yml
source_heading: AI Preferences
source_page: https://imper.ai/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Imper\naid: imper\nurl: https://imper.ai/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: shall not use AI Input or AI Output for any other purpose, including for training, refinement, or improvement\n    of any AI models.\ntrain_genai:\n  stance: prohibited\n  text: shall not use AI Input or AI Output for any other purpose, including for training, refinement, or improvement\n    of any AI models.\nai_use:\n  stance: conditional\n  text: Imper may process any AI Input solely for the purpose of generating the corresponding AI Output\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://imper.ai/llms.txt\n  x-probed: https://imper.ai\n"
source_yaml_url: https://artifacts.apis.io/imper/ai-preferences/imper-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Imper's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cybersecurity
- Identity Verification
- Impersonation Detection
- Social Engineering Defense
- Workforce Security
- Fraud Prevention
- Help Desk Security
---
