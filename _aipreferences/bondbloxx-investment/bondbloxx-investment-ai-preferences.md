---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use headless browsers, browser automation tools, or AI agents to systematically access the Service;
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
    x-probed: https://bondbloxxetf.com
  train_ai:
    stance: prohibited
    text: Use any portion of the Service, including text, data, metadata, citations, or compiled records, to train, fine-tune, evaluate, or otherwise develop any machine learning model, large language model, generative AI system, or similar technology;
  train_genai:
    stance: prohibited
    text: Use any portion of the Service, including text, data, metadata, citations, or compiled records, to train, fine-tune, evaluate, or otherwise develop any machine learning model, large language model, generative AI system, or similar technology;
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bondbloxx Investment
provenance_date: '2026-11-09'
provider_name: Bondbloxx Investment
provider_slug: bondbloxx-investment
slug: bondbloxx-investment-ai-preferences
source_date: '2026-11-09'
source_filename: bondbloxx-investment-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bondbloxxetf.com/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bondbloxx Investment\naid: bondbloxx-investment\nurl: https://bondbloxxetf.com/terms-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use any portion of the Service, including text, data, metadata, citations, or compiled records, to train,\n    fine-tune, evaluate, or otherwise develop any machine learning model, large language model, generative AI system,\n    or similar technology;\ntrain_genai:\n  stance: prohibited\n  text: Use any portion of the Service, including text, data, metadata, citations, or compiled records, to train,\n    fine-tune, evaluate, or otherwise develop\
  \ any machine learning model, large language model, generative AI system,\n    or similar technology;\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use headless browsers, browser automation tools, or AI agents to systematically access the Service;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://bondbloxxetf.com\n"
source_yaml_url: https://artifacts.apis.io/bondbloxx-investment/ai-preferences/bondbloxx-investment-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Bondbloxx Investment's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- ETFs
- Fixed Income
- Investment
- Asset Management
---
