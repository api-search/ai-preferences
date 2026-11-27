---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any automated means, including bots, scrapers, or crawlers, to access the Services beyond what is expressly permitted.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.aboon.com
  train_ai:
    stance: prohibited
    text: Use the Services for purposes of training or fine-tuning commercial artificial intelligence models or large language models.
  train_genai:
    stance: prohibited
    text: Use the Services for purposes of training or fine-tuning commercial artificial intelligence models or large language models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Aboon
provenance_date: '2026-11-09'
provider_name: Aboon
provider_slug: aboon
slug: aboon-ai-preferences
source_date: '2026-11-09'
source_filename: aboon-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.aboon.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aboon\naid: aboon\nurl: https://www.aboon.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the Services for purposes of training or fine-tuning commercial artificial intelligence models or large\n    language models.\ntrain_genai:\n  stance: prohibited\n  text: Use the Services for purposes of training or fine-tuning commercial artificial intelligence models or large\n    language models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any automated means, including bots, scrapers,\
  \ or crawlers, to access the Services beyond what is expressly\n    permitted.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.aboon.com\n"
source_yaml_url: https://artifacts.apis.io/aboon/ai-preferences/aboon-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Aboon's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Retirement
- 401k
- Wealth Management
- Financial Services
- TPA
- Recordkeeping
---
