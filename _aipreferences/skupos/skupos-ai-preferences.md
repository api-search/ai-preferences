---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or attempt to use spiders, robots, avatars, intelligent agents, or any other extraction, navigation, or search tools, except for a normal browser as used by a natural person
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You may use the outputs generated for you through its authorized use of AI Features in connection with its internal business purposes and as otherwise permitted under the Agreement.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.pdiessentials.com/llms.txt
    x-probed: https://www.skupos.com
  train_ai:
    stance: allowed
    text: PDI may use such Feedback as permitted by these Terms, including to develop, train, improve, and enhance its products, services, and models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Skupos
provenance_date: '2026-11-10'
provider_name: Skupos
provider_slug: skupos
slug: skupos-ai-preferences
source_date: '2026-11-10'
source_filename: skupos-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pdiessentials.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Skupos\naid: skupos\nurl: https://www.pdiessentials.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: PDI may use such Feedback as permitted by these Terms, including to develop, train, improve, and enhance\n    its products, services, and models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You may use the outputs generated for you through its authorized use of AI Features in connection with its\n    internal business purposes and as otherwise permitted under the Agreement.\nagent_onboarding:\n  stance: unstated\n  text:\
  \ null\nagent_actions:\n  stance: prohibited\n  text: use or attempt to use spiders, robots, avatars, intelligent agents, or any other extraction, navigation,\n    or search tools, except for a normal browser as used by a natural person\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.pdiessentials.com/llms.txt\n  x-probed: https://www.skupos.com\n"
source_yaml_url: https://artifacts.apis.io/skupos/ai-preferences/skupos-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Skupos's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Retail Technology
- Convenience Stores
- Scan Data
- Loyalty
- Point-of-Sale
- Software-as-a-Service
- Consumer Packaged Goods
---
