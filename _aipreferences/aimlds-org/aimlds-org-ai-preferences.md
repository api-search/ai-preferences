---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    content_signals: true
    llms_txt_url: https://aimlds.org/llms.txt
    x-probed: https://aimlds.org
  train_ai:
    stance: prohibited
    text: They do not grant a licence to collect this content to train AI models, and no licence for AI training use is granted.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: aimlds
provenance_date: '2026-11-09'
provider_name: aimlds
provider_slug: aimlds-org
slug: aimlds-org-ai-preferences
source_date: '2026-11-09'
source_filename: aimlds-org-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aimlds.org/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: aimlds\naid: aimlds-org\nurl: https://aimlds.org/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: They do not grant a licence to collect this content to train AI models, and no licence for AI training use\n    is granted.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://aimlds.org/llms.txt\n\
  \  x-probed: https://aimlds.org\n"
source_yaml_url: https://artifacts.apis.io/aimlds-org/ai-preferences/aimlds-org-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from aimlds's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Knowledge
- Tools
- Documentation
- Community
---
