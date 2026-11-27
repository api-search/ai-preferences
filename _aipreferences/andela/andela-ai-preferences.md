---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'You may not: (i) use any automated or programmatic method to extract data or AI Outputs or to circumvent limits on AI Outputs, including scraping, web harvesting, or web data extraction'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: 'You may not: (i) use any automated or programmatic method to extract data or AI Outputs or to circumvent limits on AI Outputs, including scraping, web harvesting, or web data extraction'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.andela.com/llms.txt
    x-probed: https://andela.com
  train_ai:
    stance: conditional
    text: Andela may freely use, retain and make available User Submissions for Andela’s business purposes (including without limitation, for purposes of training AI and machine learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Andela
provenance_date: '2026-11-09'
provider_name: Andela
provider_slug: andela
slug: andela-ai-preferences
source_date: '2026-11-09'
source_filename: andela-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.andela.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Andela\naid: andela\nurl: https://www.andela.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Andela may freely use, retain and make available User Submissions for Andela’s business purposes (including\n    without limitation, for purposes of training AI and machine learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: 'You may not: (i) use any automated or programmatic method to extract data or AI Outputs or to circumvent\n    limits on AI Outputs, including scraping, web harvesting, or web data extraction'\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'You may not: (i) use any automated or programmatic method to extract data or AI Outputs or to circumvent\n    limits on AI Outputs, including scraping, web harvesting, or web data extraction'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.andela.com/llms.txt\n  x-probed: https://andela.com\n"
source_yaml_url: https://artifacts.apis.io/andela/ai-preferences/andela-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Andela's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Enterprise
- Talent
- Artificial Intelligence
- Engineering
- Staffing
- Remote Work
- Developer Talent
- Recruiting
---
