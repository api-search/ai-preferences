---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: does not permit third parties to bulk collect student data, employer data, job descriptions, or other marketplace information from our Services through the use of automated scripts (“scraping”)
  agent_onboarding:
    stance: prohibited
    text: Creating accounts through unauthorized means, including scripts, bots, or automated crawlers is prohibited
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
    llms_txt_url: null
    x-probed: https://www.joinhandshake.com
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
name: Handshake
provenance_date: '2026-11-09'
provider_name: Handshake
provider_slug: handshake
slug: handshake-ai-preferences
source_date: '2026-11-09'
source_filename: handshake-ai-preferences.yml
source_heading: AI Preferences
source_page: https://joinhandshake.com/legal/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Handshake\naid: handshake\nurl: https://joinhandshake.com/legal/tos/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Creating accounts through unauthorized means, including scripts, bots, or automated crawlers is prohibited\nagent_actions:\n  stance: prohibited\n  text: does not permit third parties to bulk collect student data, employer data, job descriptions, or other marketplace\n    information from our Services through the use of automated\
  \ scripts (“scraping”)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.joinhandshake.com\n"
source_yaml_url: https://artifacts.apis.io/handshake/ai-preferences/handshake-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Handshake's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Human Resources
- Careers
- Recruiting
- Higher Education
- Talent
- Students
- Job
---
