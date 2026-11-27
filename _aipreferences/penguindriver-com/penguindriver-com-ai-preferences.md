---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 以自動化程式大量下載網頁（遵守 robots.txt 的搜尋與 AI 爬蟲除外），或規避流量限制、付費機制。
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: 搜尋引擎與 AI 答案引擎（例如 ChatGPT 搜尋、Perplexity、Google AI 摘要、Copilot）依 robots.txt 讀取並引用，請附上來源連結。
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://penguindriver.com/llms.txt
    x-probed: https://penguindriver.com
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
name: penguindriver-com
provenance_date: '2026-11-10'
provider_name: penguindriver-com
provider_slug: penguindriver-com
slug: penguindriver-com-ai-preferences
source_date: '2026-11-10'
source_filename: penguindriver-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://penguindriver.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: penguindriver-com\naid: penguindriver-com\nurl: https://penguindriver.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 搜尋引擎與 AI 答案引擎（例如 ChatGPT 搜尋、Perplexity、Google AI 摘要、Copilot）依 robots.txt 讀取並引用，請附上來源連結。\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 以自動化程式大量下載網頁（遵守 robots.txt 的搜尋與 AI 爬蟲除外），或規避流量限制、付費機制。\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://penguindriver.com/llms.txt\n  x-probed: https://penguindriver.com\n"
source_yaml_url: https://artifacts.apis.io/penguindriver-com/ai-preferences/penguindriver-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from penguindriver-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Taiwan
- Aggregator
- Data
---
