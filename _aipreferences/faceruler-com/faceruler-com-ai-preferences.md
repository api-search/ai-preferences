---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'We may suspend accounts that violate these terms (notably: harassment use or automated abuse of the measurement pipeline).'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: The optional deep report may include AI-generated interpretation of your measurement numbers (never your photo).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://faceruler.com/llms.txt
    x-probed: https://faceruler.com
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
name: FaceRuler
provenance_date: '2026-11-09'
provider_name: FaceRuler
provider_slug: faceruler-com
slug: faceruler-com-ai-preferences
source_date: '2026-11-09'
source_filename: faceruler-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://faceruler.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FaceRuler\naid: faceruler-com\nurl: https://faceruler.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: The optional deep report may include AI-generated interpretation of your measurement numbers (never your\n    photo).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'We may suspend accounts that violate these terms (notably: harassment use or automated abuse of the measurement\n    pipeline).'\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://faceruler.com/llms.txt\n  x-probed: https://faceruler.com\n"
source_yaml_url: https://artifacts.apis.io/faceruler-com/ai-preferences/faceruler-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from FaceRuler's own page on 2026-11-09.
synthetic: false
tags:
- Face Rating
- Attractiveness
- Artificial Intelligence
- Privacy
- Free
---
