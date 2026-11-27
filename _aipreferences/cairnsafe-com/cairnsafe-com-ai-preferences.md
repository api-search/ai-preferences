---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, crawl, or otherwise collect content, data, or answers from the site or the platform by automated means.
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
    llms_txt_url: https://cairnsafe.com/llms.txt
    x-probed: https://cairnsafe.com
  train_ai:
    stance: prohibited
    text: Use the site, the platform, its answers, or any content or data from them to build, train, fine-tune, evaluate, or distill an artificial intelligence or machine learning model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cairn
provenance_date: '2026-11-09'
provider_name: Cairn
provider_slug: cairnsafe-com
slug: cairnsafe-com-ai-preferences
source_date: '2026-11-09'
source_filename: cairnsafe-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cairnsafe.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cairn\naid: cairnsafe-com\nurl: https://cairnsafe.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the site, the platform, its answers, or any content or data from them to build, train, fine-tune, evaluate,\n    or distill an artificial intelligence or machine learning model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, crawl, or otherwise collect content, data, or answers from the site or the platform by automated\n\
  \    means.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cairnsafe.com/llms.txt\n  x-probed: https://cairnsafe.com\n"
source_yaml_url: https://artifacts.apis.io/cairnsafe-com/ai-preferences/cairnsafe-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Cairn's own page on 2026-11-09.
synthetic: false
tags:
- Company
- OSHA
- Compliance
- Safety
- Research
- Platform
---
