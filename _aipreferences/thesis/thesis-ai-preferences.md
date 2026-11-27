---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any automated means (including robots, spiders, scrapers, crawlers, or similar technologies) to access, monitor, copy, or collect content from the Site.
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
    x-probed: https://thesiscare.com
  train_ai:
    stance: prohibited
    text: Use any content from this Site to train, develop, improve, or fine-tune any artificial intelligence, machine learning, or large language model designed to generate text, images, code, audio, or other content, whether for commercial or non-commercial purposes, without our express written permission.
  train_genai:
    stance: prohibited
    text: Use any content from this Site to train, develop, improve, or fine-tune any artificial intelligence, machine learning, or large language model designed to generate text, images, code, audio, or other content
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Thesis
provenance_date: '2026-11-10'
provider_name: Thesis
provider_slug: thesis
slug: thesis-ai-preferences
source_date: '2026-11-10'
source_filename: thesis-ai-preferences.yml
source_heading: AI Preferences
source_page: https://thesiscare.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Thesis\naid: thesis\nurl: https://thesiscare.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use any content from this Site to train, develop, improve, or fine-tune any artificial intelligence, machine\n    learning, or large language model designed to generate text, images, code, audio, or other content, whether\n    for commercial or non-commercial purposes, without our express written permission.\ntrain_genai:\n  stance: prohibited\n  text: Use any content from this Site to train, develop, improve, or fine-tune any artificial intelligence, machine\n    learning, or large language\
  \ model designed to generate text, images, code, audio, or other content\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any automated means (including robots, spiders, scrapers, crawlers, or similar technologies) to access,\n    monitor, copy, or collect content from the Site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://thesiscare.com\n"
source_yaml_url: https://artifacts.apis.io/thesis/ai-preferences/thesis-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Thesis's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Artificial Intelligence
- Clinical
- Care Management
- Health Plans
- AI Agents
---
