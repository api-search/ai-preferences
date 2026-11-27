---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, scraper, or other automated means to access the Site.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: making content available within partner search, maps, place listings, discovery, video, travel, commerce, and AI-assisted answer experiences
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://atmosfy.io
  train_ai:
    stance: conditional
    text: '(e) Artificial intelligence: using and sublicensing covered content and derived information for machine-learning and foundation-model development, training, fine-tuning, testing, evaluation, and deployment, subject to applicable law, required consents, and privacy choices.'
  train_genai:
    stance: conditional
    text: '(e) Artificial intelligence: using and sublicensing covered content and derived information for machine-learning and foundation-model development, training, fine-tuning, testing, evaluation, and deployment, subject to applicable law, required consents, and privacy choices.'
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Atmosfy
provenance_date: '2026-11-09'
provider_name: Atmosfy
provider_slug: atmosfy
slug: atmosfy-ai-preferences
source_date: '2026-11-09'
source_filename: atmosfy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://atmosfy.io/terms-of-service.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Atmosfy\naid: atmosfy\nurl: https://atmosfy.io/terms-of-service.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: '(e) Artificial intelligence: using and sublicensing covered content and derived information for machine-learning\n    and foundation-model development, training, fine-tuning, testing, evaluation, and deployment, subject to applicable\n    law, required consents, and privacy choices.'\ntrain_genai:\n  stance: conditional\n  text: '(e) Artificial intelligence: using and sublicensing covered content and derived information for machine-learning\n    and foundation-model development,\
  \ training, fine-tuning, testing, evaluation, and deployment, subject to applicable\n    law, required consents, and privacy choices.'\nai_use:\n  stance: conditional\n  text: making content available within partner search, maps, place listings, discovery, video, travel, commerce,\n    and AI-assisted answer experiences\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, scraper, or other automated means to access the Site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://atmosfy.io\n"
source_yaml_url: https://artifacts.apis.io/atmosfy/ai-preferences/atmosfy-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Atmosfy's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Video
- Maps
- Location
- Social
- Discovery
- Local
- Restaurant
- User Generated Content
- AI Training Data
---
