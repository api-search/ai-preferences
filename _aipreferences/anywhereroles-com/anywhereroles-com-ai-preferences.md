---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Introduce malicious code, automated abuse, or excessive traffic.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Some Pro features (a tailored CV or cover letter, and the AI mock interview) are produced by a third-party AI model. They run only after you agree to them.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://anywhereroles.com/llms.txt
    x-probed: https://anywhereroles.com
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
name: AnywhereRoles
provenance_date: '2026-11-09'
provider_name: AnywhereRoles
provider_slug: anywhereroles-com
slug: anywhereroles-com-ai-preferences
source_date: '2026-11-09'
source_filename: anywhereroles-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://anywhereroles.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AnywhereRoles\naid: anywhereroles-com\nurl: https://anywhereroles.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Some Pro features (a tailored CV or cover letter, and the AI mock interview) are produced by a third-party\n    AI model. They run only after you agree to them.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Introduce malicious code, automated abuse, or excessive traffic.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://anywhereroles.com/llms.txt\n  x-probed: https://anywhereroles.com\n"
source_yaml_url: https://artifacts.apis.io/anywhereroles-com/ai-preferences/anywhereroles-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from AnywhereRoles's own page on 2026-11-09.
synthetic: false
tags:
- Remote Jobs
- Job Search
- Aggregator
- Software-as-a-Service
- Productivity
---
