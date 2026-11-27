---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to access (or attempt to access) any of the services by any automated means (including use of scripts or web crawlers) or means other than through the interface that is provided by PlanYear.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://planyear.com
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
name: PlanYear
provenance_date: '2026-11-10'
provider_name: PlanYear
provider_slug: planyear
slug: planyear-ai-preferences
source_date: '2026-11-10'
source_filename: planyear-ai-preferences.yml
source_heading: AI Preferences
source_page: https://planyear.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PlanYear\naid: planyear\nurl: https://planyear.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to access (or attempt to access) any of the services by any automated means (including use\n    of scripts or web crawlers) or means other than through the interface that is provided by PlanYear.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://planyear.com\n"
source_yaml_url: https://artifacts.apis.io/planyear/ai-preferences/planyear-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from PlanYear's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Benefits
- Insurance
- Platform
- Consulting
---
