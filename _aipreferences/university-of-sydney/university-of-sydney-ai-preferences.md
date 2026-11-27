---
claim_count: 1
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
    stance: conditional
    text: During your studies at the University, you’re allowed to use artificial intelligence (AI) tools as a general learning aid. However, there are limitations on how you can use these tools to complete assessments.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.sydney.edu.au
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: University of Sydney
provenance_date: '2026-11-10'
provider_name: University of Sydney
provider_slug: university-of-sydney
slug: university-of-sydney-ai-preferences
source_date: '2026-11-10'
source_filename: university-of-sydney-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sydney.edu.au/students/academic-integrity/artificial-intelligence.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of Sydney\naid: university-of-sydney\nurl: https://www.sydney.edu.au/students/academic-integrity/artificial-intelligence.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: During your studies at the University, you’re allowed to use artificial intelligence (AI) tools as a general\n    learning aid. However, there are limitations on how you can use these tools to complete assessments.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.sydney.edu.au\n"
source_yaml_url: https://artifacts.apis.io/university-of-sydney/ai-preferences/university-of-sydney-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from University of Sydney's own page on 2026-11-10.
synthetic: false
tags:
- University
- Higher Education
- Education
- Australia
- Group of Eight
- Research
- Identity Federation
- Research Repository
- Course Catalog
- Library
---
