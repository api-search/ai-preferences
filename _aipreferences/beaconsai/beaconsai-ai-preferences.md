---
claim_count: 3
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
    text: Beacons may share your Inputs with the AI Services for this purpose
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://beacons.ai/llms.txt
    x-probed: https://beacons.ai
  train_ai:
    stance: allowed
    text: Your Content may be used by Beacons, or third-party providers of the AI Services, to train, develop, enhance, evolve and improve the Service and the underlying artificial intelligence models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Beacons.ai
provenance_date: '2026-11-09'
provider_name: Beacons.ai
provider_slug: beaconsai
slug: beaconsai-ai-preferences
source_date: '2026-11-09'
source_filename: beaconsai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://beacons.ai/i/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Beacons.ai\naid: beaconsai\nurl: https://beacons.ai/i/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: Your Content may be used by Beacons, or third-party providers of the AI Services, to train, develop, enhance,\n    evolve and improve the Service and the underlying artificial intelligence models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Beacons may share your Inputs with the AI Services for this purpose\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you\
  \ shall not use any manual or automated software, devices or other processes (including but not limited\n    to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://beacons.ai/llms.txt\n  x-probed: https://beacons.ai\n"
source_yaml_url: https://artifacts.apis.io/beaconsai/ai-preferences/beaconsai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Beacons.ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Creator Economy
- Link-in-bio
- Creator Website Builder
- Creator Storefront
- Media Kit
- Email Marketing
- Affiliate Marketing
- Creator Monetization
- Influencer Software
- MCP
- Agent-Native
---
