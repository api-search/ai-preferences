---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any automated tools, bots, scrapers, or data harvesting technologies to extract data from the Service beyond what is explicitly permitted by the API or your subscription plan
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
    llms_txt_url: https://spotwise.ai/llms.txt
    x-probed: https://spotwise.ai
  train_ai:
    stance: conditional
    text: use Platform Data to build, train, or improve any competing product, service, database, or artificial intelligence model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Spotwise
provenance_date: '2026-11-10'
provider_name: Spotwise
provider_slug: spotwise-inc
slug: spotwise-inc-ai-preferences
source_date: '2026-11-10'
source_filename: spotwise-inc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://spotwise.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Spotwise\naid: spotwise-inc\nurl: https://spotwise.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use Platform Data to build, train, or improve any competing product, service, database, or artificial intelligence\n    model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any automated tools, bots, scrapers, or data harvesting technologies to extract data from the Service\n    beyond what is explicitly permitted by the\
  \ API or your subscription plan\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://spotwise.ai/llms.txt\n  x-probed: https://spotwise.ai\n"
source_yaml_url: https://artifacts.apis.io/spotwise-inc/ai-preferences/spotwise-inc-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Spotwise's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Broadcast Media
- Advertising
- Media Monitoring
- Sales Intelligence
- Lead Generation
- Artificial Intelligence
- Radio
- MCP
- Agents
- Attribution
---
