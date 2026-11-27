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
    llms_txt_url: https://datasaur.ai/llms.txt
    x-probed: https://datasaur.ai
  train_ai:
    stance: conditional
    text: If you are receiving a Free Access Subscription, you agree that Datasaur may use your Customer Data in a de-identified and/or aggregated manner in order to improve its own products and services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Datasaur
provenance_date: '2026-11-09'
provider_name: Datasaur
provider_slug: datasaur
slug: datasaur-ai-preferences
source_date: '2026-11-09'
source_filename: datasaur-ai-preferences.yml
source_heading: AI Preferences
source_page: https://datasaur.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Datasaur\naid: datasaur\nurl: https://datasaur.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: If you are receiving a Free Access Subscription, you agree that Datasaur may use your Customer Data in a\n    de-identified and/or aggregated manner in order to improve its own products and services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://datasaur.ai/llms.txt\n  x-probed: https://datasaur.ai\n"
source_yaml_url: https://artifacts.apis.io/datasaur/ai-preferences/datasaur-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Datasaur's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Enterprise Saas
- Data Labeling
- Artificial Intelligence
- Machine Learning
- LLM
- Natural Language Processing
- Data Annotation
- GraphQL
---
