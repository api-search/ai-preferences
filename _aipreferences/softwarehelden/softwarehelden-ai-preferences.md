---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: by means of manual or automated mechanisms (e.g. bots, robots or scrapers) not authorized by Softwarehelden;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: the Customer Materials processed by the Customer with the Platform Software and/or the Apps will be transferred to one or more third-party providers for this purpose.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://softwarehelden.com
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
name: Softwarehelden
provenance_date: '2026-11-10'
provider_name: Softwarehelden
provider_slug: softwarehelden
slug: softwarehelden-ai-preferences
source_date: '2026-11-10'
source_filename: softwarehelden-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.softwarehelden.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Softwarehelden\naid: softwarehelden\nurl: https://www.softwarehelden.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: the Customer Materials processed by the Customer with the Platform Software and/or the Apps will be transferred\n    to one or more third-party providers for this purpose.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: by means of manual or automated mechanisms (e.g. bots, robots or scrapers)\
  \ not authorized by Softwarehelden;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://softwarehelden.com\n"
source_yaml_url: https://artifacts.apis.io/softwarehelden/ai-preferences/softwarehelden-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Softwarehelden's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Digital Transformation
- Automation
- Automotive Testing
---
