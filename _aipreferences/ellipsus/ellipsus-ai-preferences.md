---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Don't attack our systems; scrape our services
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
    x-probed: https://ellipsus.com
  train_ai:
    stance: prohibited
    text: this license does not—and will never—extend to the use of your content for training or developing machine learning or AI models of any kind.
  train_genai:
    stance: prohibited
    text: this license does not—and will never—extend to the use of your content for training or developing machine learning or AI models of any kind.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ellipsus
provenance_date: '2026-11-09'
provider_name: Ellipsus
provider_slug: ellipsus
slug: ellipsus-ai-preferences
source_date: '2026-11-09'
source_filename: ellipsus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ellipsus.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ellipsus\naid: ellipsus\nurl: https://ellipsus.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: this license does not—and will never—extend to the use of your content for training or developing machine\n    learning or AI models of any kind.\ntrain_genai:\n  stance: prohibited\n  text: this license does not—and will never—extend to the use of your content for training or developing machine\n    learning or AI models of any kind.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text:\
  \ Don't attack our systems; scrape our services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ellipsus.com\n"
source_yaml_url: https://artifacts.apis.io/ellipsus/ai-preferences/ellipsus-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Ellipsus's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Collaborative Writing
- Writing Tools
- Content Creation
- Version Control
- Productivity
- Software-as-a-Service
---
