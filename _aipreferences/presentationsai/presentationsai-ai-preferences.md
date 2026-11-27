---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you shall not use any manual or automated software, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Our Service may utilize certain publicly available artificial intelligence platforms, algorithms and models (“ Third Party AI ”) to generate certain responses, templates, suggestions, drafts, materials and results
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.presentations.ai/llms.txt
    x-probed: https://www.presentations.ai
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Presentations.ai
provenance_date: '2026-11-10'
provider_name: Presentations.ai
provider_slug: presentationsai
slug: presentationsai-ai-preferences
source_date: '2026-11-10'
source_filename: presentationsai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.presentations.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Presentations.ai\naid: presentationsai\nurl: https://www.presentations.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Our Service may utilize certain publicly available artificial intelligence platforms, algorithms and models\n    (“ Third Party AI ”) to generate certain responses, templates, suggestions, drafts, materials and results\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you shall not use any manual or automated\
  \ software, devices or other processes (including but not limited\n    to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.presentations.ai/llms.txt\n  x-probed: https://www.presentations.ai\n"
source_yaml_url: https://artifacts.apis.io/presentationsai/ai-preferences/presentationsai-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Presentations.ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Presentations
- Generative AI
- Productivity
- Software-as-a-Service
- Slides
- Design
---
