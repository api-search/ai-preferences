---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: To monitor, scrape, index, or otherwise copy any of the material on the Sites by means of any robot, spider, or other automatic device, process, or means
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: including any use of the Sites' content for training, fine tuning, or grounding the machine learning or AI system or as part of a retrieval-augmented generation
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.businessinsider.com/llms.txt
    x-probed: https://www.businessinsider.com
  train_ai:
    stance: prohibited
    text: To develop any software program, model, algorithm, or generative AI tool, including, but not limited to, training or using the Sites' content in connection with the development or operation of a machine learning or artificial intelligence (AI) system
  train_genai:
    stance: prohibited
    text: To develop any software program, model, algorithm, or generative AI tool, including, but not limited to, training or using the Sites' content in connection with the development or operation of a machine learning or artificial intelligence (AI) system
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Business Insider
provenance_date: '2026-11-09'
provider_name: Business Insider
provider_slug: business-insider
slug: business-insider-ai-preferences
source_date: '2026-11-09'
source_filename: business-insider-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.businessinsider.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Business Insider\naid: business-insider\nurl: https://www.businessinsider.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: To develop any software program, model, algorithm, or generative AI tool, including, but not limited to,\n    training or using the Sites' content in connection with the development or operation of a machine learning or\n    artificial intelligence (AI) system\ntrain_genai:\n  stance: prohibited\n  text: To develop any software program, model, algorithm, or generative AI tool, including, but not limited to,\n    training or using the Sites' content in connection\
  \ with the development or operation of a machine learning or\n    artificial intelligence (AI) system\nai_use:\n  stance: prohibited\n  text: including any use of the Sites' content for training, fine tuning, or grounding the machine learning or\n    AI system or as part of a retrieval-augmented generation\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: To monitor, scrape, index, or otherwise copy any of the material on the Sites by means of any robot, spider,\n    or other automatic device, process, or means\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.businessinsider.com/llms.txt\n  x-probed: https://www.businessinsider.com\n"
source_yaml_url: https://artifacts.apis.io/business-insider/ai-preferences/business-insider-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Business Insider's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Media
- News
- Business
- Finance
- Technology
- Publishing
---
