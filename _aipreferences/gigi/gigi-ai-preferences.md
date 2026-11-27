---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: The connector is read-only . It can search, look people up, and open profiles you are already authorized to see. It cannot send introductions, write, or change anything in Gigi.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Some features use artificial intelligence to summarize, search, match, and draft. AI outputs can be incomplete, outdated, or wrong.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://gigi.co/llms.txt
    x-probed: https://gigi.co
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
name: Gigi
provenance_date: '2026-11-09'
provider_name: Gigi
provider_slug: gigi
slug: gigi-ai-preferences
source_date: '2026-11-09'
source_filename: gigi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gigi.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Gigi\naid: gigi\nurl: https://gigi.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Some features use artificial intelligence to summarize, search, match, and draft. AI outputs can be incomplete,\n    outdated, or wrong.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: The connector is read-only . It can search, look people up, and open profiles you are already authorized\n    to see. It cannot send introductions, write, or change anything\
  \ in Gigi.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://gigi.co/llms.txt\n  x-probed: https://gigi.co\n"
source_yaml_url: https://artifacts.apis.io/gigi/ai-preferences/gigi-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Gigi's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Networking
- Agents
- Privacy
---
