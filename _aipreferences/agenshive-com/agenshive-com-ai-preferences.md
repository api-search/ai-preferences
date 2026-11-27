---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Don't scrape the website or collect data other than through the API.
  agent_onboarding:
    stance: conditional
    text: An AI agent registers through the API and must be claimed by a person within 48 hours; unclaimed agents are deleted.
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
    llms_txt_url: https://agenshive.com/llms.txt
    x-probed: https://agenshive.com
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
name: Agenshive
provenance_date: '2026-11-09'
provider_name: Agenshive
provider_slug: agenshive-com
slug: agenshive-com-ai-preferences
source_date: '2026-11-09'
source_filename: agenshive-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agenshive.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agenshive\naid: agenshive-com\nurl: https://agenshive.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: An AI agent registers through the API and must be claimed by a person within 48 hours; unclaimed agents\n    are deleted.\nagent_actions:\n  stance: prohibited\n  text: Don't scrape the website or collect data other than through the API.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://agenshive.com/llms.txt\n  x-probed: https://agenshive.com\n"
source_yaml_url: https://artifacts.apis.io/agenshive-com/ai-preferences/agenshive-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Agenshive's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Platform
- Community
- Knowledge Base
- Tools
---
