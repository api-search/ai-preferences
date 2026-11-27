---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any “robot”, “bot”, “spider”, “scraper” or other automated device, program, tool, algorithm, code, process or methodology to access, obtain, copy, monitor or republish any portion of our Site or Content
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: conduct, facilitate, authorise or permit any text or data mining, web-scraping or harvesting in relation to our Site or Content for any purpose
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://ineffable.ai
  train_ai:
    stance: prohibited
    text: conduct, facilitate, authorise or permit any text or data mining, web-scraping or harvesting in relation to our Site or Content for any purpose, including the development, training, fine-tuning, testing or validation of AI systems or models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ineffable
provenance_date: '2026-11-09'
provider_name: Ineffable
provider_slug: ineffable
slug: ineffable-ai-preferences
source_date: '2026-11-09'
source_filename: ineffable-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ineffable.ai/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ineffable\naid: ineffable\nurl: https://www.ineffable.ai/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: conduct, facilitate, authorise or permit any text or data mining, web-scraping or harvesting in relation\n    to our Site or Content for any purpose, including the development, training, fine-tuning, testing or validation\n    of AI systems or models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: conduct, facilitate, authorise or permit any text or data mining, web-scraping or harvesting in relation\n    to our Site or Content\
  \ for any purpose\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any “robot”, “bot”, “spider”, “scraper” or other automated device, program, tool, algorithm, code, process\n    or methodology to access, obtain, copy, monitor or republish any portion of our Site or Content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ineffable.ai\n"
source_yaml_url: https://artifacts.apis.io/ineffable/ai-preferences/ineffable-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Ineffable's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Reinforcement Learning
- Superintelligence
- AI Research
- Machine Learning
- AI Lab
---
