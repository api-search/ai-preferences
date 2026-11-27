---
api_specs:
- filename: cloudsight-images-api-openapi.yml
  format: yaml
  label: CloudSight Images API
  slug: cloudsight-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudsight/openapi/cloudsight-images-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: You must not create accounts with the Service through unauthorized means, including but not limited to, by using an automated device, script, bot, spider, crawler or scraper.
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
    x-probed: https://cloudsight.ai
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
name: CloudSight
provenance_date: '2026-11-09'
provider_name: CloudSight
provider_slug: cloudsight
slug: cloudsight-ai-preferences
source_date: '2026-11-09'
source_filename: cloudsight-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cloudsight.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CloudSight\naid: cloudsight\nurl: https://cloudsight.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You must not create accounts with the Service through unauthorized means, including but not limited to,\n    by using an automated device, script, bot, spider, crawler or scraper.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://cloudsight.ai\n"
source_yaml_url: https://artifacts.apis.io/cloudsight/ai-preferences/cloudsight-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from CloudSight's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Computer Vision
- Image Recognition
- Image Captioning
- Classification
- Media
---
