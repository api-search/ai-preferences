---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: '"crawls," "scrapes," or "spiders" any page, data, or portion of or relating to the Services or Content (through use of manual or automated means);'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You grant illoca the right to process your Personal User Submission using our artificial intelligence design platform to generate outputs
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://illoca.com/llms.txt
    x-probed: https://illoca.com
  train_ai:
    stance: prohibited
    text: illoca does not use Personal User Submissions, User Submissions, or any personal information or inputs to train, build, or optimize any of its artificial intelligence or machine learning models, nor does illoca permit any third parties to use such data for these purposes.
  train_genai:
    stance: prohibited
    text: illoca does not use Personal User Submissions, User Submissions, or any personal information or inputs to train, build, or optimize any of its artificial intelligence or machine learning models, nor does illoca permit any third parties to use such data for these purposes.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: illoca
provenance_date: '2026-11-09'
provider_name: illoca
provider_slug: illoca
slug: illoca-ai-preferences
source_date: '2026-11-09'
source_filename: illoca-ai-preferences.yml
source_heading: AI Preferences
source_page: https://illoca.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: illoca\naid: illoca\nurl: https://illoca.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: illoca does not use Personal User Submissions, User Submissions, or any personal information or inputs to\n    train, build, or optimize any of its artificial intelligence or machine learning models, nor does illoca permit\n    any third parties to use such data for these purposes.\ntrain_genai:\n  stance: prohibited\n  text: illoca does not use Personal User Submissions, User Submissions, or any personal information or inputs to\n    train, build, or optimize any of its artificial\
  \ intelligence or machine learning models, nor does illoca permit\n    any third parties to use such data for these purposes.\nai_use:\n  stance: allowed\n  text: You grant illoca the right to process your Personal User Submission using our artificial intelligence design\n    platform to generate outputs\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: '\"crawls,\" \"scrapes,\" or \"spiders\" any page, data, or portion of or relating to the Services or Content\n    (through use of manual or automated means);'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://illoca.com/llms.txt\n  x-probed: https://illoca.com\n"
source_yaml_url: https://artifacts.apis.io/illoca/ai-preferences/illoca-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from illoca's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Architecture
- Design
- Generative AI
- Architectural Design
- CAD
- BIM
---
