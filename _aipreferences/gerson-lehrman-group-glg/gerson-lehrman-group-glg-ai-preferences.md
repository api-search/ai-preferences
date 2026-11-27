---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: support, authorize, or use software, devices, scripts, robots, or any other means or processes (including crawlers, browser plugins and add-ons, or any other technology) to scrape Network Member Information from GLG emails, reports, or systems.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You may use AI Output only for informational and business purposes and not as a substitute for professional or other advice.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://glg.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: GLG does not store or process a client’s data to train a large language model, and GLG is not building a custom AI model.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Gerson Lehrman Group (GLG)
provenance_date: '2026-11-09'
provider_name: Gerson Lehrman Group (GLG)
provider_slug: gerson-lehrman-group-glg
slug: gerson-lehrman-group-glg-ai-preferences
source_date: '2026-11-09'
source_filename: gerson-lehrman-group-glg-ai-preferences.yml
source_heading: AI Preferences
source_page: https://glg.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Gerson Lehrman Group (GLG)\naid: gerson-lehrman-group-glg\nurl: https://glg.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: GLG does not store or process a client’s data to train a large language model, and GLG is not building a\n    custom AI model.\nai_use:\n  stance: conditional\n  text: You may use AI Output only for informational and business purposes and not as a substitute for professional\n    or other advice.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: support,\
  \ authorize, or use software, devices, scripts, robots, or any other means or processes (including\n    crawlers, browser plugins and add-ons, or any other technology) to scrape Network Member Information from GLG\n    emails, reports, or systems.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://glg.com\n"
source_yaml_url: https://artifacts.apis.io/gerson-lehrman-group-glg/ai-preferences/gerson-lehrman-group-glg-ai-preferences.yml
stated_fields:
- train_genai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Gerson Lehrman Group (GLG)'s own page on 2026-11-09.
synthetic: false
tags:
- Company
- Expert Network
- Market Research
- Insights
- Consulting
- Professional Services
- Advisory
---
