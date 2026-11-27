---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any automated system (including “robots,” “spiders,” or “offline readers”) that sends more requests to our servers than a human could reasonably produce in the same period using a standard browser.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: BookNook does not currently use generative AI or large-language-model features in its Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.booknook.com
  train_ai:
    stance: prohibited
    text: Use any content, data, or output from the Services to train or improve external AI or machine-learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BookNook
provenance_date: '2026-11-09'
provider_name: BookNook
provider_slug: booknook
slug: booknook-ai-preferences
source_date: '2026-11-09'
source_filename: booknook-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.booknook.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BookNook\naid: booknook\nurl: https://www.booknook.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use any content, data, or output from the Services to train or improve external AI or machine-learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: BookNook does not currently use generative AI or large-language-model features in its Services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any automated system (including “robots,” “spiders,” or “offline readers”) that\
  \ sends more requests\n    to our servers than a human could reasonably produce in the same period using a standard browser.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.booknook.com\n"
source_yaml_url: https://artifacts.apis.io/booknook/ai-preferences/booknook-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from BookNook's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Education
- EdTech
- Tutoring
- K-12
- Learning Platform
- Reading
- Mathematics
- Student Data
- Rostering
---
