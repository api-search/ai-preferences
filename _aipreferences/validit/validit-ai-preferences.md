---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you may not activate or permit the activation of any computer application or other means, including software such as Crawlers, Robots, etc., for the purpose of searching, scanning, copying, or automatic retrieval of contents from the Digital services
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
    x-probed: https://validit.ai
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
name: Valid.it
provenance_date: '2026-11-10'
provider_name: Valid.it
provider_slug: validit
slug: validit-ai-preferences
source_date: '2026-11-10'
source_filename: validit-ai-preferences.yml
source_heading: AI Preferences
source_page: https://validit.ai/terms-of-use-agreement/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Valid.it\naid: validit\nurl: https://validit.ai/terms-of-use-agreement/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you may not activate or permit the activation of any computer application or other means, including software\n    such as Crawlers, Robots, etc., for the purpose of searching, scanning, copying, or automatic retrieval of contents\n    from the Digital services\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://validit.ai\n"
source_yaml_url: https://artifacts.apis.io/validit/ai-preferences/validit-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Valid.it's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fraud Prevention
- Identity Verification
- Deepfake Detection
- Deception Detection
- Artificial Intelligence
- KYC
- Security
---
