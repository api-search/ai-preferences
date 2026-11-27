---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: User shall not use, develop, authorize any third party to engage in, or otherwise support any "deep-link", "page-scrape", "data mining", "robot", "spider" or other automatic device, program, algorithm or methodology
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
    llms_txt_url: https://brilliant.org/llms.txt
    x-probed: https://brilliant.org
  train_ai:
    stance: prohibited
    text: This prohibition extends to any use of such methods for the purpose of training artificial intelligence (AI), machine learning models, or any other third-party data-driven technology.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Brilliant
provenance_date: '2026-11-09'
provider_name: Brilliant
provider_slug: brilliant-org
slug: brilliant-org-ai-preferences
source_date: '2026-11-09'
source_filename: brilliant-org-ai-preferences.yml
source_heading: AI Preferences
source_page: https://brilliant.org/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Brilliant\naid: brilliant-org\nurl: https://brilliant.org/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: This prohibition extends to any use of such methods for the purpose of training artificial intelligence\n    (AI), machine learning models, or any other third-party data-driven technology.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: User shall not use, develop, authorize any third party to engage in, or otherwise support any\
  \ \"deep-link\",\n    \"page-scrape\", \"data mining\", \"robot\", \"spider\" or other automatic device, program, algorithm or methodology\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://brilliant.org/llms.txt\n  x-probed: https://brilliant.org\n"
source_yaml_url: https://artifacts.apis.io/brilliant-org/ai-preferences/brilliant-org-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Brilliant's own page on 2026-11-09.
synthetic: false
tags:
- Learning
- E-Learning
- Education
- STEM
- Mathematics
- Computer Science
- Data Science
- Science
- Interactive Learning
- Adaptive Learning
- Intelligent Tutoring
- Artificial Intelligence
- EdTech
- Consumer Subscription
- Mobile Learning
---
