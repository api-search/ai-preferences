---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: copying, distributing, or disclosing any part of the Service in any medium, including without limitation by any automated or non-automated “scraping”
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Any user data collected may be transferred to third party AI tools in connection with the Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://playvs.com
  train_ai:
    stance: allowed
    text: We may, either now or in the future, collect your user data that we may use for developing, improving, or training personalized AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Play Versus
provenance_date: '2026-11-10'
provider_name: Play Versus
provider_slug: play-versus
slug: play-versus-ai-preferences
source_date: '2026-11-10'
source_filename: play-versus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://playvs.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Play Versus\naid: play-versus\nurl: https://playvs.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: We may, either now or in the future, collect your user data that we may use for developing, improving, or\n    training personalized AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Any user data collected may be transferred to third party AI tools in connection with the Services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: copying, distributing, or disclosing\
  \ any part of the Service in any medium, including without limitation\n    by any automated or non-automated “scraping”\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://playvs.com\n"
source_yaml_url: https://artifacts.apis.io/play-versus/ai-preferences/play-versus-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Play Versus's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Esports
- Gaming
- Education
- Scholastic
- Competitions
- EdTech
---
