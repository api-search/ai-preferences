---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated tools, scripts, or bots to access the Service except for accessibility tools used by an individual user;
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
    x-probed: https://recordo.app
  train_ai:
    stance: conditional
    text: We do not allow our AI providers to use Your Content to train their general-purpose AI models offered to the public.
  train_genai:
    stance: conditional
    text: We do not allow our AI providers to use Your Content to train their general-purpose AI models offered to the public.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: recordo-app
provenance_date: '2026-11-10'
provider_name: recordo-app
provider_slug: recordo-app
slug: recordo-app-ai-preferences
source_date: '2026-11-10'
source_filename: recordo-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://recordo.app/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: recordo-app\naid: recordo-app\nurl: https://recordo.app/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not allow our AI providers to use Your Content to train their general-purpose AI models offered to\n    the public.\ntrain_genai:\n  stance: conditional\n  text: We do not allow our AI providers to use Your Content to train their general-purpose AI models offered to\n    the public.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated tools, scripts, or bots\
  \ to access the Service except for accessibility tools used by an individual\n    user;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://recordo.app\n"
source_yaml_url: https://artifacts.apis.io/recordo-app/ai-preferences/recordo-app-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from recordo-app's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Productivity
- ADHD
- Mental Health
---
