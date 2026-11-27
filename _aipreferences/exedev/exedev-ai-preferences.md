---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated or non-automated means to access the Service for “scraping” (except that public search engines may use spiders to create searchable indices of public materials, only as specified in the robots.txt file)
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
    llms_txt_url: https://exe.dev/llms.txt
    x-probed: https://exe.dev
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
name: exe.dev
provenance_date: '2026-11-09'
provider_name: exe.dev
provider_slug: exedev
slug: exedev-ai-preferences
source_date: '2026-11-09'
source_filename: exedev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://exe.dev/docs/terms-of-service.md
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: exe.dev\naid: exedev\nurl: https://exe.dev/docs/terms-of-service.md\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated or non-automated means to access the Service for “scraping” (except that public search\n    engines may use spiders to create searchable indices of public materials, only as specified in the robots.txt\n    file)\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://exe.dev/llms.txt\n  x-probed: https://exe.dev\n"
source_yaml_url: https://artifacts.apis.io/exedev/ai-preferences/exedev-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from exe.dev's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Developer Tools
- Cloud Computing
- Virtual Machines
- Sandbox
- AI Agents
- Infrastructure
- SSH
---
