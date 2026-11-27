---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in the systematic retrieval of Content.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: including with artificial intelligence tools, or in any way exploit any part of the Content
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.lecturio.com/llms.txt
    x-probed: https://www.lecturio.com
  train_ai:
    stance: prohibited
    text: YOU MAY NOT USE CONTENT TO TRAIN AI MODELS OR USE CONTENT FOR OTHER PURPOSES SUCH AS TRAINING A MACHINE LEARNING OR ARTIFICIAL INTELLIGENCE MODEL, WITHOUT EXPRESS PERMISSION OF LECTURIO.
  train_genai:
    stance: prohibited
    text: Use electronic content from the Services to test, process, analyse, train, generate output from, or develop any form of artificial intelligence or machine learning tool or software
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Lecturio
provenance_date: '2026-11-09'
provider_name: Lecturio
provider_slug: lecturio
slug: lecturio-ai-preferences
source_date: '2026-11-09'
source_filename: lecturio-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.lecturio.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Lecturio\naid: lecturio\nurl: https://www.lecturio.com/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: YOU MAY NOT USE CONTENT TO TRAIN AI MODELS OR USE CONTENT FOR OTHER PURPOSES SUCH AS TRAINING A MACHINE\n    LEARNING OR ARTIFICIAL INTELLIGENCE MODEL, WITHOUT EXPRESS PERMISSION OF LECTURIO.\ntrain_genai:\n  stance: prohibited\n  text: Use electronic content from the Services to test, process, analyse, train, generate output from, or develop\n    any form of artificial intelligence or machine learning tool or software\nai_use:\n  stance: prohibited\n\
  \  text: including with artificial intelligence tools, or in any way exploit any part of the Content\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Engage in the systematic retrieval of Content.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.lecturio.com/llms.txt\n  x-probed: https://www.lecturio.com\n"
source_yaml_url: https://artifacts.apis.io/lecturio/ai-preferences/lecturio-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Lecturio's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Ai Enterprise Software
- Education
- EdTech
- Medical Education
- Nursing Education
- E-Learning
- Healthcare
- Exam Preparation
- Simulation
---
