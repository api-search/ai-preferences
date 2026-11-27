---
claim_count: 2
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
    llms_txt_url: https://schoolai.com/llms.txt
    x-probed: https://schoolai.com
  train_ai:
    stance: prohibited
    text: use the SchoolAI Technology for the design, development, use or deployment of any software program or service, including but not limited to any purpose related to the training, testing, validating, or operating of any software or service incorporating a large language model
  train_genai:
    stance: prohibited
    text: or any other algorithm, model, or process of a nature commonly referred to as artificial intelligence (“AI Tools”)
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SchoolAI
provenance_date: '2026-11-10'
provider_name: SchoolAI
provider_slug: schoolai
slug: schoolai-ai-preferences
source_date: '2026-11-10'
source_filename: schoolai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://schoolai.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SchoolAI\naid: schoolai\nurl: https://schoolai.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the SchoolAI Technology for the design, development, use or deployment of any software program or service,\n    including but not limited to any purpose related to the training, testing, validating, or operating of any software\n    or service incorporating a large language model\ntrain_genai:\n  stance: prohibited\n  text: or any other algorithm, model, or process of a nature commonly referred to as artificial intelligence (“AI\n    Tools”)\nai_use:\n  stance: unstated\n  text:\
  \ null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://schoolai.com/llms.txt\n  x-probed: https://schoolai.com\n"
source_yaml_url: https://artifacts.apis.io/schoolai/ai-preferences/schoolai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from SchoolAI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Education
- EdTech
- Learning
- Teachers
- K-12
- Higher Education
---
