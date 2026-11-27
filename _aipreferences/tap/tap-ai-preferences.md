---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not access the Services through automated or non-human means, whether through a bot, script or otherwise
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: AI assessment scores are designed as decision-support tools only. All assessment scores and preliminary evaluations are reviewed and validated by qualified human reviewers
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://tap3d.com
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
name: Tap
provenance_date: '2026-11-10'
provider_name: Tap
provider_slug: tap
slug: tap-ai-preferences
source_date: '2026-11-10'
source_filename: tap-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.tap3d.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tap\naid: tap\nurl: https://www.tap3d.com/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: AI assessment scores are designed as decision-support tools only. All assessment scores and preliminary\n    evaluations are reviewed and validated by qualified human reviewers\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not access the Services through automated or non-human means, whether through a bot, script or\n    otherwise\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://tap3d.com\n"
source_yaml_url: https://artifacts.apis.io/tap/ai-preferences/tap-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Tap's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Training
- Manufacturing
- Virtual Reality
- Workforce Development
- Education
- Skills Assessment
- E-Learning
---
