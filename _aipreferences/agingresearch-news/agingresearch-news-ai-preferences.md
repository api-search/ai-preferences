---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: When you allow an assistant, it acts for you within what you allowed
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: 'Nothing is sold inside an assistant: plans are bought on agingresearch.news or in our iPhone and iPad app.'
  ai_use:
    stance: allowed
    text: You can connect ARN to ChatGPT, Claude and other AI assistants
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://agingresearch.news/llms.txt
    x-probed: https://agingresearch.news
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
name: AgingResearch.News
provenance_date: '2026-11-09'
provider_name: AgingResearch.News
provider_slug: agingresearch-news
slug: agingresearch-news-ai-preferences
source_date: '2026-11-09'
source_filename: agingresearch-news-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agingresearch.news/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgingResearch.News\naid: agingresearch-news\nurl: https://agingresearch.news/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You can connect ARN to ChatGPT, Claude and other AI assistants\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: When you allow an assistant, it acts for you within what you allowed\nagent_purchases:\n  stance: prohibited\n  text: 'Nothing is sold inside an assistant: plans are bought on agingresearch.news or in our iPhone\
  \ and iPad app.'\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agingresearch.news/llms.txt\n  x-probed: https://agingresearch.news\n"
source_yaml_url: https://artifacts.apis.io/agingresearch-news/ai-preferences/agingresearch-news-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from AgingResearch.News's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Aging
- Longevity
- Artificial Intelligence
- Research
- News
---
