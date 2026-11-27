---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: At any time in our sole discretion, we can limit or block AI Agents from using the Services, using whatever technical means we choose.
  agent_onboarding:
    stance: conditional
    text: An AI Agent must not access, use, or interact with Services unless, at all times, the AI Agent identifies itself and operates in strict compliance with the following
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
    x-probed: https://www.philo.com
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
name: Philo
provenance_date: '2026-11-10'
provider_name: Philo
provider_slug: philo
slug: philo-ai-preferences
source_date: '2026-11-10'
source_filename: philo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.philo.com/about/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Philo\naid: philo\nurl: https://www.philo.com/about/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: An AI Agent must not access, use, or interact with Services unless, at all times, the AI Agent identifies\n    itself and operates in strict compliance with the following\nagent_actions:\n  stance: conditional\n  text: At any time in our sole discretion, we can limit or block AI Agents from using the Services, using whatever\n\
  \    technical means we choose.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.philo.com\n"
source_yaml_url: https://artifacts.apis.io/philo/ai-preferences/philo-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Philo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Streaming
- Television
- Video
- Media
- Entertainment
- Live TV
- Advertising
- Consumer
---
