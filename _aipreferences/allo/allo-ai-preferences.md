---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using manual or automated software or other means to access, "scrape," "crawl" or "spider" any pages contained in Services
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
    llms_txt_url: https://allo.io/llms.txt
    x-probed: https://allo.io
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
name: ALLO
provenance_date: '2026-11-09'
provider_name: ALLO
provider_slug: allo
slug: allo-ai-preferences
source_date: '2026-11-09'
source_filename: allo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://allo.io/legal/en/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ALLO\naid: allo\nurl: https://allo.io/legal/en/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using manual or automated software or other means to access, \"scrape,\" \"crawl\" or \"spider\" any pages contained\n    in Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://allo.io/llms.txt\n  x-probed: https://allo.io\n"
source_yaml_url: https://artifacts.apis.io/allo/ai-preferences/allo-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ALLO's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Collaboration
- Design
- Project Management
- Artificial Intelligence
---
