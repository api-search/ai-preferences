---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Do not use Idam's search results to build a search index, automate crawling or scraping, or develop, train or evaluate AI models.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Idam can use current public information to assist with your requested task.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://blinkhost.me/llms.txt
    x-probed: https://blinkhost.me
  train_ai:
    stance: prohibited
    text: Do not use Idam's search results to build a search index, automate crawling or scraping, or develop, train or evaluate AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: blinkhost-me
provenance_date: '2026-11-09'
provider_name: blinkhost-me
provider_slug: blinkhost-me
slug: blinkhost-me-ai-preferences
source_date: '2026-11-09'
source_filename: blinkhost-me-ai-preferences.yml
source_heading: AI Preferences
source_page: https://blinkhost.me/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: blinkhost-me\naid: blinkhost-me\nurl: https://blinkhost.me/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Do not use Idam's search results to build a search index, automate crawling or scraping, or develop, train\n    or evaluate AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Idam can use current public information to assist with your requested task.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Do not use Idam's search results to build a search index, automate\
  \ crawling or scraping, or develop, train\n    or evaluate AI models.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://blinkhost.me/llms.txt\n  x-probed: https://blinkhost.me\n"
source_yaml_url: https://artifacts.apis.io/blinkhost-me/ai-preferences/blinkhost-me-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from blinkhost-me's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Platform
- Full-Stack
- Developer Tools
- Edge Deployment
---
