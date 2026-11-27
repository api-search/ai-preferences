---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated or programmatic method to extract data or output from the Platform, including scraping, web harvesting, or web data extraction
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
    x-probed: https://kaiber.ai
  train_ai:
    stance: conditional
    text: Kaiber will not use your User Content to train any generative AI models without your permission.
  train_genai:
    stance: conditional
    text: Kaiber will not use your User Content to train any generative AI models without your permission.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Kaiber
provenance_date: '2026-11-09'
provider_name: Kaiber
provider_slug: kaiber
slug: kaiber-ai-preferences
source_date: '2026-11-09'
source_filename: kaiber-ai-preferences.yml
source_heading: AI Preferences
source_page: https://kaiber.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kaiber\naid: kaiber\nurl: https://kaiber.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Kaiber will not use your User Content to train any generative AI models without your permission.\ntrain_genai:\n  stance: conditional\n  text: Kaiber will not use your User Content to train any generative AI models without your permission.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated or programmatic method to extract data or output from the Platform, including scraping,\n  \
  \  web harvesting, or web data extraction\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://kaiber.ai\n"
source_yaml_url: https://artifacts.apis.io/kaiber/ai-preferences/kaiber-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Kaiber's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Generative AI
- Video
- Video Generation
- Creative Tools
- Media
---
