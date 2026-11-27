---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use ArcAgent to violate law, infringe intellectual property or privacy rights, evade payment or platform controls, interfere with verification, upload malware, attempt unauthorized access, scrape private data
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.arcagent.dev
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
name: ArcAgent
provenance_date: '2026-11-09'
provider_name: ArcAgent
provider_slug: arcagent-dev
slug: arcagent-dev-ai-preferences
source_date: '2026-11-09'
source_filename: arcagent-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.arcagent.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ArcAgent\naid: arcagent-dev\nurl: https://www.arcagent.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use ArcAgent to violate law, infringe intellectual property or privacy rights, evade payment\n    or platform controls, interfere with verification, upload malware, attempt unauthorized access, scrape private\n    data\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.arcagent.dev\n"
source_yaml_url: https://artifacts.apis.io/arcagent-dev/ai-preferences/arcagent-dev-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ArcAgent's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Bounties
- Software Development
- Outsourcing
- Automation
---
