---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated scripts, bots, or scraping tools to access the Service, except through our published APIs
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Your content is processed by our AI Providers solely for the purpose of fulfilling your generation requests.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://moonchild.ai/llms.txt
    x-probed: https://www.moonchild.ai
  train_ai:
    stance: conditional
    text: We do not use your User Content or Generated Content to train proprietary AI models without your consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Moonchild
provenance_date: '2026-11-10'
provider_name: Moonchild
provider_slug: moonchild
slug: moonchild-ai-preferences
source_date: '2026-11-10'
source_filename: moonchild-ai-preferences.yml
source_heading: AI Preferences
source_page: https://moonchild.ai/terms_of_service.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Moonchild\naid: moonchild\nurl: https://moonchild.ai/terms_of_service.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not use your User Content or Generated Content to train proprietary AI models without your consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Your content is processed by our AI Providers solely for the purpose of fulfilling your generation requests.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated scripts, bots, or scraping tools to access the Service,\
  \ except through our published APIs\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://moonchild.ai/llms.txt\n  x-probed: https://www.moonchild.ai\n"
source_yaml_url: https://artifacts.apis.io/moonchild/ai-preferences/moonchild-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Moonchild's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Design
- Product
- Collaboration
- Automation
- Platform
---
