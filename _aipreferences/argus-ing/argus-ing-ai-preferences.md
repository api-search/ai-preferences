---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Argus reads only public pages, and it follows the rules in each site's robots.txt.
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
    llms_txt_url: https://argus.ing/llms.txt
    x-probed: https://argus.ing
  train_ai:
    stance: prohibited
    text: Other customers cannot see them, and neither we nor OpenAI use them to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Argus
provenance_date: '2026-11-09'
provider_name: Argus
provider_slug: argus-ing
slug: argus-ing-ai-preferences
source_date: '2026-11-09'
source_filename: argus-ing-ai-preferences.yml
source_heading: AI Preferences
source_page: https://argus.ing/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Argus\naid: argus-ing\nurl: https://argus.ing/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Other customers cannot see them, and neither we nor OpenAI use them to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Argus reads only public pages, and it follows the rules in each site's robots.txt.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://argus.ing/llms.txt\n  x-probed: https://argus.ing\n"
source_yaml_url: https://artifacts.apis.io/argus-ing/ai-preferences/argus-ing-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Argus's own page on 2026-11-09.
synthetic: false
tags:
- Tender
- Procurement
- Analytics
- Artificial Intelligence
- Belgium
---
