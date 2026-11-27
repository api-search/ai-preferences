---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: To use any automated system, including without limitation “robots,” “spiders,” “offline readers,” etc., to access the Services in a manner that sends more request messages to the Alta servers than a human can reasonably produce
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You authorize Alta and its third-party providers to process your User Content to provide you with AI Functions.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.altadaily.com/llms.txt
    x-probed: https://altadaily.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: allowed
    text: manual review and annotation of User Content (including photographs and body-related data) by authorized Alta personnel for purposes of quality assurance, model training (including Reinforcement Learning from Human Feedback)
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Alta
provenance_date: '2026-11-09'
provider_name: Alta
provider_slug: alta
slug: alta-ai-preferences
source_date: '2026-11-09'
source_filename: alta-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.altadaily.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Alta\naid: alta\nurl: https://www.altadaily.com/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: allowed\n  text: manual review and annotation of User Content (including photographs and body-related data) by authorized\n    Alta personnel for purposes of quality assurance, model training (including Reinforcement Learning from Human\n    Feedback)\nai_use:\n  stance: allowed\n  text: You authorize Alta and its third-party providers to process your User Content to provide you with AI Functions.\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: prohibited\n  text: To use any automated system, including without limitation “robots,” “spiders,” “offline readers,” etc.,\n    to access the Services in a manner that sends more request messages to the Alta servers than a human can reasonably\n    produce\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.altadaily.com/llms.txt\n  x-probed: https://altadaily.com\n"
source_yaml_url: https://artifacts.apis.io/alta/ai-preferences/alta-ai-preferences.yml
stated_fields:
- train_genai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Alta's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Fashion
- Styling
- Shopping
- E-Commerce
- Consumer Applications
- Generative AI
- Agentic Commerce
---
