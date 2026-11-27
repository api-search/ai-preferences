---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'Use automated tools (including robots, spiders, scrapers, or AI systems) to access, copy, or monitor the Website, except as follows:'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: We permit AI systems to access and index publicly available Content (such as blog articles and public resources) for the purpose of generating informational responses, subject to the following conditions
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.welcometothejungle.com
  train_ai:
    stance: conditional
    text: Use of any Content for training or improving commercial AI models requires a separate licensing agreement
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Welcome to the Jungle
provenance_date: '2026-11-10'
provider_name: Welcome to the Jungle
provider_slug: welcome-to-the-jungle
slug: welcome-to-the-jungle-ai-preferences
source_date: '2026-11-10'
source_filename: welcome-to-the-jungle-ai-preferences.yml
source_heading: AI Preferences
source_page: https://solutions.welcometothejungle.com/en/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Welcome to the Jungle\naid: welcome-to-the-jungle\nurl: https://solutions.welcometothejungle.com/en/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use of any Content for training or improving commercial AI models requires a separate licensing agreement\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: We permit AI systems to access and index publicly available Content (such as blog articles and public resources)\n    for the purpose of generating informational responses, subject to the following conditions\nagent_onboarding:\n  stance:\
  \ unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 'Use automated tools (including robots, spiders, scrapers, or AI systems) to access, copy, or monitor the\n    Website, except as follows:'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.welcometothejungle.com\n"
source_yaml_url: https://artifacts.apis.io/welcome-to-the-jungle/ai-preferences/welcome-to-the-jungle-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Welcome to the Jungle's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Human Resources
- Recruiting
- Applicant Tracking
- Job
- Employer Branding
- Talent Acquisition
- France
---
