---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use manual or automated software, devices, robots, spiders, or other processes to "crawl" or "spider" or to retrieve, index, "scrape", "data mine" or in any way gather information, content or other materials from the Platform in an unauthorized manner
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Customer acknowledges and agrees that Customer Data will be transmitted to and processed by such AI Features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://cluely.com
  train_ai:
    stance: conditional
    text: For Free Services and Pro Tier Services, except as otherwise agreed to by Cluely, Customer expressly grants Cluely and its authorized sub-processors permission to use Customer Data to train Cluely's and its authorized sub-processors' artificial intelligence and machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cluely
provenance_date: '2026-11-09'
provider_name: Cluely
provider_slug: cluely
slug: cluely-ai-preferences
source_date: '2026-11-09'
source_filename: cluely-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cluely.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cluely\naid: cluely\nurl: https://cluely.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: For Free Services and Pro Tier Services, except as otherwise agreed to by Cluely, Customer expressly grants\n    Cluely and its authorized sub-processors permission to use Customer Data to train Cluely's and its authorized\n    sub-processors' artificial intelligence and machine learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Customer acknowledges and agrees that Customer Data will be transmitted to and processed by such AI Features\n\
  agent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use manual or automated software, devices, robots, spiders, or other processes to \"crawl\" or \"spider\" or\n    to retrieve, index, \"scrape\", \"data mine\" or in any way gather information, content or other materials from\n    the Platform in an unauthorized manner\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://cluely.com\n"
source_yaml_url: https://artifacts.apis.io/cluely/ai-preferences/cluely-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Cluely's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Meeting Assistant
- Productivity
- Transcription
- Speech Recognition
- Sales
- Real-Time
- Command Line Interface
---
