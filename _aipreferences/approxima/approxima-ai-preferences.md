---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Screenshots and page content from your application are sent to third-party AI providers during test execution.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://approxima.ai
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
name: Approxima
provenance_date: '2026-11-09'
provider_name: Approxima
provider_slug: approxima
slug: approxima-ai-preferences
source_date: '2026-11-09'
source_filename: approxima-ai-preferences.yml
source_heading: AI Preferences
source_page: https://approxima.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Approxima\naid: approxima\nurl: https://approxima.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Screenshots and page content from your application are sent to third-party AI providers during test execution.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://approxima.ai\n"
source_yaml_url: https://artifacts.apis.io/approxima/ai-preferences/approxima-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Approxima's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Software Development
- AI Agents
- Testing
- QA
- CI/CD
- Pull Request
- Developer Tools
- Y Combinator
---
