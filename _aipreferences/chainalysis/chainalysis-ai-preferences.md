---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, or automated process to scrape, crawl, index, copy, or extract any aspect of the Services or Chainalysis Data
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
    llms_txt_url: https://www.chainalysis.com/llms.txt
    x-probed: https://www.chainalysis.com
  train_ai:
    stance: prohibited
    text: use the Services or any output thereof to train, retrain, or otherwise develop any artificial intelligence, machine learning, large language models, neural networks, algorithms, or other similar systems
  train_genai:
    stance: prohibited
    text: use the Services or any output thereof to train, retrain, or otherwise develop any artificial intelligence, machine learning, large language models, neural networks, algorithms, or other similar systems
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Chainalysis
provenance_date: '2026-11-09'
provider_name: Chainalysis
provider_slug: chainalysis
slug: chainalysis-ai-preferences
source_date: '2026-11-09'
source_filename: chainalysis-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.chainalysis.com/msa1023/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chainalysis\naid: chainalysis\nurl: https://www.chainalysis.com/msa1023/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Services or any output thereof to train, retrain, or otherwise develop any artificial intelligence,\n    machine learning, large language models, neural networks, algorithms, or other similar systems\ntrain_genai:\n  stance: prohibited\n  text: use the Services or any output thereof to train, retrain, or otherwise develop any artificial intelligence,\n    machine learning, large language models, neural networks, algorithms, or other similar systems\nai_use:\n\
  \  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, or automated process to scrape, crawl, index, copy, or extract any aspect of the\n    Services or Chainalysis Data\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.chainalysis.com/llms.txt\n  x-probed: https://www.chainalysis.com\n"
source_yaml_url: https://artifacts.apis.io/chainalysis/ai-preferences/chainalysis-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Chainalysis's own page on 2026-11-09.
synthetic: false
tags:
- Compliance
- AML
- Transaction Monitoring
- Sanctions
- Investigations
- Blockchain Analytics
- Risk Management
- Cryptocurrency
---
