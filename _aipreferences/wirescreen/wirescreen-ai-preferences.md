---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Any scraping, spidering, or other automated means of collecting information.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: 'Without our prior written consent, you shall not, directly or indirectly: Access, collect, scrape, extract, index, copy, reproduce, republish, distribute, display, or otherwise use the Content or any data from the Services by automated means'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.wirescreen.ai
  train_ai:
    stance: prohibited
    text: Use, train, fine-tune, evaluate, benchmark, test, develop, improve or otherwise employ the Content or any data or metadata from the Services in connection with any machine learning, artificial intelligence, generative AI, neural network, large language model, or similar system
  train_genai:
    stance: prohibited
    text: in connection with any machine learning, artificial intelligence, generative AI, neural network, large language model, or similar system, model, algorithm, or process
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: WireScreen
provenance_date: '2026-11-10'
provider_name: WireScreen
provider_slug: wirescreen
slug: wirescreen-ai-preferences
source_date: '2026-11-10'
source_filename: wirescreen-ai-preferences.yml
source_heading: AI Preferences
source_page: https://wirescreen.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: WireScreen\naid: wirescreen\nurl: https://wirescreen.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use, train, fine-tune, evaluate, benchmark, test, develop, improve or otherwise employ the Content or any\n    data or metadata from the Services in connection with any machine learning, artificial intelligence, generative\n    AI, neural network, large language model, or similar system\ntrain_genai:\n  stance: prohibited\n  text: in connection with any machine learning, artificial intelligence, generative AI, neural network, large language\n    model, or similar system,\
  \ model, algorithm, or process\nai_use:\n  stance: prohibited\n  text: 'Without our prior written consent, you shall not, directly or indirectly: Access, collect, scrape, extract,\n    index, copy, reproduce, republish, distribute, display, or otherwise use the Content or any data from the Services\n    by automated means'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Any scraping, spidering, or other automated means of collecting information.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.wirescreen.ai\n"
source_yaml_url: https://artifacts.apis.io/wirescreen/ai-preferences/wirescreen-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from WireScreen's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Business
- Intelligence
- China
- Risk Management
- Compliance
---
