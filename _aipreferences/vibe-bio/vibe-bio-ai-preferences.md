---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not access the Services through automated or non-human means, whether through a bot, script or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://vibebio.com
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
name: Vibe Bio
provenance_date: '2026-11-10'
provider_name: Vibe Bio
provider_slug: vibe-bio
slug: vibe-bio-ai-preferences
source_date: '2026-11-10'
source_filename: vibe-bio-ai-preferences.yml
source_heading: AI Preferences
source_page: https://vibebio.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vibe Bio\naid: vibe-bio\nurl: https://vibebio.com/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: You will not access the Services through automated or non-human means, whether through a bot, script or\n    otherwise\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make\
  \ purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://vibebio.com\n"
source_yaml_url: https://artifacts.apis.io/vibe-bio/ai-preferences/vibe-bio-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Vibe Bio's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Biopharma
- Artificial Intelligence
- Drug Discovery
- Business Development
- Life Sciences
- Rare Disease
- Venture Fund
---
