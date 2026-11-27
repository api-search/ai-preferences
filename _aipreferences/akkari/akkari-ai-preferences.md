---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: We do not create accounts on your behalf.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: to comply with law - including processing by AI models, some operated by third-party providers.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://akkari.io
  train_ai:
    stance: prohibited
    text: We do not use Customer Data to train AI models, and the third-party AI providers we use do not train their models on Customer Data under our agreements with them. We will train or fine-tune AI models on Customer Data only with your opt-in, which you may withdraw at any time.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Akkari
provenance_date: '2026-11-09'
provider_name: Akkari
provider_slug: akkari
slug: akkari-ai-preferences
source_date: '2026-11-09'
source_filename: akkari-ai-preferences.yml
source_heading: AI Preferences
source_page: https://akkari.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Akkari\naid: akkari\nurl: https://akkari.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Customer Data to train AI models, and the third-party AI providers we use do not train their\n    models on Customer Data under our agreements with them. We will train or fine-tune AI models on Customer Data\n    only with your opt-in, which you may withdraw at any time.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: to comply with law - including processing by AI models, some operated by third-party providers.\nagent_onboarding:\n  stance:\
  \ prohibited\n  text: We do not create accounts on your behalf.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://akkari.io\n"
source_yaml_url: https://artifacts.apis.io/akkari/ai-preferences/akkari-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
summary_line: 3 quoted statements, read from Akkari's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Customer Operations
- Customer Success
- Artificial Intelligence
- Automation
- Workflow Automation
- Software-as-a-Service
- Y Combinator
- AI Agents
---
