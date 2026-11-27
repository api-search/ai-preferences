---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Do not use bots or scripts to access the Services.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services include an AI math explainer. It is a chatbot that answers math questions and explains math ideas. All users can use it.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://joinoutsmart.com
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
name: Outsmart College
provenance_date: '2026-11-10'
provider_name: Outsmart College
provider_slug: outsmart-college
slug: outsmart-college-ai-preferences
source_date: '2026-11-10'
source_filename: outsmart-college-ai-preferences.yml
source_heading: AI Preferences
source_page: https://joinoutsmart.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Outsmart College\naid: outsmart-college\nurl: https://joinoutsmart.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services include an AI math explainer. It is a chatbot that answers math questions and explains math\n    ideas. All users can use it.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Do not use bots or scripts to access the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n \
  \ content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://joinoutsmart.com\n"
source_yaml_url: https://artifacts.apis.io/outsmart-college/ai-preferences/outsmart-college-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Outsmart College's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Education
- EdTech
- Higher Education
- Artificial Intelligence
- Learning
- Consumer
---
