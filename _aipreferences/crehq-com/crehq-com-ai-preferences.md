---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: CREHQ expressly prohibits AI training crawlers from accessing our data.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: Input CREHQ data into generative AI tools, chatbots, or automated systems that synthesize, transform, or redistribute the data
  signals:
    ai_txt_url: https://crehq.com/ai.txt
    aipref_header: false
    content_signals: true
    llms_txt_url: https://crehq.com/llms.txt
    x-probed: https://crehq.com
  train_ai:
    stance: conditional
    text: Use CREHQ data, in whole or in part, to train, fine-tune, validate, or improve any artificial intelligence system, machine learning model, large language model (LLM), neural network, or similar technology without a separate Enterprise AI License agreement
  train_genai:
    stance: conditional
    text: Build or improve large language models (LLMs), foundation models, or generative AI systems
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CREHQ
provenance_date: '2026-11-09'
provider_name: CREHQ
provider_slug: crehq-com
slug: crehq-com-ai-preferences
source_date: '2026-11-09'
source_filename: crehq-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://crehq.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CREHQ\naid: crehq-com\nurl: https://crehq.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use CREHQ data, in whole or in part, to train, fine-tune, validate, or improve any artificial intelligence\n    system, machine learning model, large language model (LLM), neural network, or similar technology without a\n    separate Enterprise AI License agreement\ntrain_genai:\n  stance: conditional\n  text: Build or improve large language models (LLMs), foundation models, or generative AI systems\nai_use:\n  stance: prohibited\n  text: Input CREHQ data into generative AI tools, chatbots,\
  \ or automated systems that synthesize, transform, or\n    redistribute the data\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: CREHQ expressly prohibits AI training crawlers from accessing our data.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: https://crehq.com/ai.txt\n  llms_txt_url: https://crehq.com/llms.txt\n  x-probed: https://crehq.com\n"
source_yaml_url: https://artifacts.apis.io/crehq-com/ai-preferences/crehq-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from CREHQ's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Commercial Real Estate
- Location Intelligence
- Location Data
- Datasets
- Franchise Data
- Site Selection
- MCP
- Data Licensing
---
