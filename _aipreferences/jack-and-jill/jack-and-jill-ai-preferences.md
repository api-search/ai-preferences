---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: If we believe that an account has been registered using a bot or other automated methods, we will remove it.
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
    llms_txt_url: https://www.jackandjill.ai/llms.txt
    x-probed: https://jackandjill.ai
  train_ai:
    stance: conditional
    text: We also use this input to improve our Services more generally, for the benefit of all of our users.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Jack & Jill
provenance_date: '2026-11-09'
provider_name: Jack & Jill
provider_slug: jack-and-jill
slug: jack-and-jill-ai-preferences
source_date: '2026-11-09'
source_filename: jack-and-jill-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.jackandjill.ai/terms/us
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Jack & Jill\naid: jack-and-jill\nurl: https://www.jackandjill.ai/terms/us\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We also use this input to improve our Services more generally, for the benefit of all of our users.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: If we believe that an account has been registered using a bot or other automated methods, we will remove\n    it.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.jackandjill.ai/llms.txt\n  x-probed: https://jackandjill.ai\n"
source_yaml_url: https://artifacts.apis.io/jack-and-jill/ai-preferences/jack-and-jill-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
summary_line: 2 quoted statements, read from Jack & Jill's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Recruiting
- Hiring
- Talent
- Human Resources
- AI Agents
- Job Search
---
