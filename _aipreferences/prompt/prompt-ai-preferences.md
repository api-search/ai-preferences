---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Not to use any robot, spider, or other automatic or manual device or process for the purpose of harvesting or compiling information on the Site for purposes other than for a generally available search engine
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
    llms_txt_url: https://www.prompthealth.com/llms.txt
    x-probed: https://www.prompthealth.com
  train_ai:
    stance: prohibited
    text: 'You will not, directly or indirectly, use, or permit any third party to use, any Resources obtained from or through the Site: (i) as a training set for machine learning or the training of an artificial intelligence'
  train_genai:
    stance: prohibited
    text: (iii) in any generative artificial intelligence software, tools or technologies, including, but not limited to, any natural language processing, deep learning algorithms, or machine learning models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Prompt
provenance_date: '2026-11-10'
provider_name: Prompt
provider_slug: prompt
slug: prompt-ai-preferences
source_date: '2026-11-10'
source_filename: prompt-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.prompthealth.com/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Prompt\naid: prompt\nurl: https://www.prompthealth.com/legal/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 'You will not, directly or indirectly, use, or permit any third party to use, any Resources obtained from\n    or through the Site: (i) as a training set for machine learning or the training of an artificial intelligence'\ntrain_genai:\n  stance: prohibited\n  text: (iii) in any generative artificial intelligence software, tools or technologies, including, but not limited\n    to, any natural language processing, deep learning algorithms, or machine learning\
  \ models\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Not to use any robot, spider, or other automatic or manual device or process for the purpose of harvesting\n    or compiling information on the Site for purposes other than for a generally available search engine\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.prompthealth.com/llms.txt\n  x-probed: https://www.prompthealth.com\n"
source_yaml_url: https://artifacts.apis.io/prompt/ai-preferences/prompt-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Prompt's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Electronic Health Records
- Practice Management
- Physical Therapy
- Rehabilitation Therapy
- Health IT
- Medical Billing
- Patient Engagement
- Artificial Intelligence
---
