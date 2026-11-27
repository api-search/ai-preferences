---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: run or use any processes that run or are activated while Customer is not logged on to the Services or that “crawl,” “scrape,” or “spider” the Services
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
    llms_txt_url: https://cdn.prod.website-files.com/6388a088c0a35a9c812b566a/685047f9ad089beeeb0435d5_llms.txt
    x-probed: https://www.permitflow.com
  train_ai:
    stance: conditional
    text: we may collect, process, and utilize data generated through your interactions with our platform to improve and refine our machine learning models, including large language models (LLMs).
  train_genai:
    stance: conditional
    text: including large language models (LLMs).
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: PermitFlow
provenance_date: '2026-11-10'
provider_name: PermitFlow
provider_slug: permitflow
slug: permitflow-ai-preferences
source_date: '2026-11-10'
source_filename: permitflow-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.permitflow.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PermitFlow\naid: permitflow\nurl: https://www.permitflow.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: we may collect, process, and utilize data generated through your interactions with our platform to improve\n    and refine our machine learning models, including large language models (LLMs).\ntrain_genai:\n  stance: conditional\n  text: including large language models (LLMs).\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: run or use any processes that run or are\
  \ activated while Customer is not logged on to the Services or that\n    “crawl,” “scrape,” or “spider” the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cdn.prod.website-files.com/6388a088c0a35a9c812b566a/685047f9ad089beeeb0435d5_llms.txt\n  x-probed: https://www.permitflow.com\n"
source_yaml_url: https://artifacts.apis.io/permitflow/ai-preferences/permitflow-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from PermitFlow's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Construction
- Permitting
- Government
- Compliance
- Real Estate
- Construction Technology
- Artificial Intelligence
---
