---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using manual or automated software or other means to access, “scrape,” “crawl” or “spider” any pages contained in Company Properties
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
    llms_txt_url: https://www.cliptalk.pro/llms.txt
    x-probed: https://cliptalk.pro
  train_ai:
    stance: prohibited
    text: directly or indirectly uses Company Properties (including, but not limited to, output therefrom) to create, train, develop, or improve similar or competitive products or services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ClipTalk
provenance_date: '2026-11-09'
provider_name: ClipTalk
provider_slug: cliptalk-pro
slug: cliptalk-pro-ai-preferences
source_date: '2026-11-09'
source_filename: cliptalk-pro-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cliptalk.pro/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ClipTalk\naid: cliptalk-pro\nurl: https://www.cliptalk.pro/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: directly or indirectly uses Company Properties (including, but not limited to, output therefrom) to create,\n    train, develop, or improve similar or competitive products or services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using manual or automated software or other means to access, “scrape,” “crawl”\
  \ or “spider” any pages contained\n    in Company Properties\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.cliptalk.pro/llms.txt\n  x-probed: https://cliptalk.pro\n"
source_yaml_url: https://artifacts.apis.io/cliptalk-pro/ai-preferences/cliptalk-pro-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from ClipTalk's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Video
- Social Media
- Automation
---
