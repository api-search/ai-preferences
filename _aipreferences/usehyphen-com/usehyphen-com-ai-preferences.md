---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, or other automated means to access, collect, or index the Site or its content, except for general-purpose search engines that follow our robots.txt instructions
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
    llms_txt_url: null
    x-probed: https://usehyphen.com
  train_ai:
    stance: prohibited
    text: use Site content to train, fine-tune, or evaluate any artificial intelligence or machine learning model, or to build a dataset, without our prior written consent
  train_genai:
    stance: prohibited
    text: use Site content to train, fine-tune, or evaluate any artificial intelligence or machine learning model, or to build a dataset, without our prior written consent
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Hyphen
provenance_date: '2026-11-10'
provider_name: Hyphen
provider_slug: usehyphen-com
slug: usehyphen-com-ai-preferences
source_date: '2026-11-10'
source_filename: usehyphen-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.usehyphen.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hyphen\naid: usehyphen-com\nurl: https://www.usehyphen.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use Site content to train, fine-tune, or evaluate any artificial intelligence or machine learning model,\n    or to build a dataset, without our prior written consent\ntrain_genai:\n  stance: prohibited\n  text: use Site content to train, fine-tune, or evaluate any artificial intelligence or machine learning model,\n    or to build a dataset, without our prior written consent\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, or other automated means to access, collect, or index the Site or its content,\n    except for general-purpose search engines that follow our robots.txt instructions\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://usehyphen.com\n"
source_yaml_url: https://artifacts.apis.io/usehyphen-com/ai-preferences/usehyphen-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Hyphen's own page on 2026-11-10.
synthetic: false
tags:
- Food Production
- Kitchen Management
- Order Management
- Inventory Forecasting
- Labor Management
---
