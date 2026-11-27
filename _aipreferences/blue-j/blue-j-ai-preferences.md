---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (b) access, monitor or copy any part of the Blue J Platform or the Content using any robot, spider, scraper or other automated means;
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
    x-probed: https://www.bluej.com
  train_ai:
    stance: conditional
    text: (l) subject to applicable law, use output from the Blue J Platform or the Content to develop models that compete with Blue J.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Blue J
provenance_date: '2026-11-09'
provider_name: Blue J
provider_slug: blue-j
slug: blue-j-ai-preferences
source_date: '2026-11-09'
source_filename: blue-j-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bluej.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Blue J\naid: blue-j\nurl: https://www.bluej.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: (l) subject to applicable law, use output from the Blue J Platform or the Content to develop models that\n    compete with Blue J.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (b) access, monitor or copy any part of the Blue J Platform or the Content using any robot, spider, scraper\n    or other automated means;\nagent_purchases:\n \
  \ stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.bluej.com\n"
source_yaml_url: https://artifacts.apis.io/blue-j/ai-preferences/blue-j-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Blue J's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Tax
- Legal
- Research
- Compliance
- Software-as-a-Service
- Professional Services
---
