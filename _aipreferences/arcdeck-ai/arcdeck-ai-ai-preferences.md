---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use bots, scrapers or automated tools to access Arcdeck, except search engines indexing our public pages.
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
    llms_txt_url: https://arcdeck.ai/llms.txt
    x-probed: https://arcdeck.ai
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
name: Arcdeck
provenance_date: '2026-11-09'
provider_name: Arcdeck
provider_slug: arcdeck-ai
slug: arcdeck-ai-ai-preferences
source_date: '2026-11-09'
source_filename: arcdeck-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://arcdeck.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Arcdeck\naid: arcdeck-ai\nurl: https://arcdeck.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use bots, scrapers or automated tools to access Arcdeck, except search engines indexing our public pages.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://arcdeck.ai/llms.txt\n  x-probed:\
  \ https://arcdeck.ai\n"
source_yaml_url: https://artifacts.apis.io/arcdeck-ai/ai-preferences/arcdeck-ai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Arcdeck's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Presentation
- Automation
- Software-as-a-Service
- Productivity
---
