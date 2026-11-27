---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Service
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Service
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You may not (a) rely on AI Tutor Content or AI Outputs as the basis for legally binding, high-stakes, or safety-critical decisions affecting individuals or for other high-risk or regulated decision-making;
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.datacamp.com/llms.txt
    x-probed: https://datacamp.com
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
name: DataCamp
provenance_date: '2026-11-09'
provider_name: DataCamp
provider_slug: datacamp
slug: datacamp-ai-preferences
source_date: '2026-11-09'
source_filename: datacamp-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.datacamp.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DataCamp\naid: datacamp\nurl: https://www.datacamp.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You may not (a) rely on AI Tutor Content or AI Outputs as the basis for legally binding, high-stakes, or\n    safety-critical decisions affecting individuals or for other high-risk or regulated decision-making;\nagent_onboarding:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Service\nagent_actions:\n\
  \  stance: prohibited\n  text: to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.datacamp.com/llms.txt\n  x-probed: https://datacamp.com\n"
source_yaml_url: https://artifacts.apis.io/datacamp/ai-preferences/datacamp-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from DataCamp's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data Science
- Education
- E-Learning
- Online Courses
- Data Analytics
- Python
- R
- SQL
- EdTech
- Upskilling
- Artificial Intelligence
---
