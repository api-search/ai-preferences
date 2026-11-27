---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or use the Site or Site Content via mechanical, programmatic, robotic, scripted or any other automated means
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: regardless of the data delivery method, neither the Site nor the Site Content may be used in conjunction with a generative AI solution
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://seed.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: neither the Site nor the Site Content may be used in conjunction with a generative AI solution
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Seed Health
provenance_date: '2026-11-10'
provider_name: Seed Health
provider_slug: seed-health
slug: seed-health-ai-preferences
source_date: '2026-11-10'
source_filename: seed-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://seed.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Seed Health\naid: seed-health\nurl: https://seed.com/terms-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: neither the Site nor the Site Content may be used in conjunction with a generative AI solution\nai_use:\n  stance: prohibited\n  text: regardless of the data delivery method, neither the Site nor the Site Content may be used in conjunction\n    with a generative AI solution\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access or use the Site or Site Content via mechanical,\
  \ programmatic, robotic, scripted or any other automated\n    means\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://seed.com\n"
source_yaml_url: https://artifacts.apis.io/seed-health/ai-preferences/seed-health-ai-preferences.yml
stated_fields:
- train_genai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Seed Health's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Health
- Consumer Products
- Life Sciences
- Microbiome
- Probiotics
- Nutrition
- Subscription Commerce
- Direct to Consumer
- Biotechnology
---
