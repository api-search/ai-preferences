---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use of robots, bots, spiders, crawlers, scripts, code, software, or any manual or automatic device, program, tool, algorithm, process, or methodology designed to data mine or scrape the material, content, data, or information from the Services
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
    llms_txt_url: null
    x-probed: https://www.pearson.com
  train_ai:
    stance: prohibited
    text: Use of such Works for text and data mining is only permitted with the express and written consent of Pearson Education and otherwise prohibited to the fullest extent permitted by law.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Pearson
provenance_date: '2026-11-10'
provider_name: Pearson
provider_slug: pearson
slug: pearson-ai-preferences
source_date: '2026-11-10'
source_filename: pearson-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pearson.com/en-us/legal-information/terms-of-use.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pearson\naid: pearson\nurl: https://www.pearson.com/en-us/legal-information/terms-of-use.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use of such Works for text and data mining is only permitted with the express and written consent of Pearson\n    Education and otherwise prohibited to the fullest extent permitted by law.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use of robots, bots, spiders, crawlers, scripts, code, software, or any\
  \ manual or automatic device, program,\n    tool, algorithm, process, or methodology designed to data mine or scrape the material, content, data, or information\n    from the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.pearson.com\n"
source_yaml_url: https://artifacts.apis.io/pearson/ai-preferences/pearson-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Pearson's own page on 2026-11-10.
synthetic: false
tags:
- Education
- Learning
- Assessment
- Certification
- Publishing
- EdTech
- Qualifications
- Testing
- LMS
- Workforce Skills
---
