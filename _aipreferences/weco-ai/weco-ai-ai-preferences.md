---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Automatically or programmatically extracting data or Output, except through features or interfaces documented by Weco and used in accordance with these Terms.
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
    llms_txt_url: https://www.weco.ai/llms.txt
    x-probed: https://www.weco.ai
  train_ai:
    stance: prohibited
    text: We will not use your Content to train any AI or machine learning model.
  train_genai:
    stance: prohibited
    text: We will not use your Content to train any AI or machine learning model.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Weco Ai
provenance_date: '2026-11-10'
provider_name: Weco Ai
provider_slug: weco-ai
slug: weco-ai-ai-preferences
source_date: '2026-11-10'
source_filename: weco-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.weco.ai/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Weco Ai\naid: weco-ai\nurl: https://www.weco.ai/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We will not use your Content to train any AI or machine learning model.\ntrain_genai:\n  stance: prohibited\n  text: We will not use your Content to train any AI or machine learning model.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Automatically or programmatically extracting data or Output, except through features or interfaces documented\n    by Weco and used in accordance with\
  \ these Terms.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.weco.ai/llms.txt\n  x-probed: https://www.weco.ai\n"
source_yaml_url: https://artifacts.apis.io/weco-ai/ai-preferences/weco-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Weco Ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Research
- Platform
- Open Source
---
