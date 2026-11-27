---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, crawler, scraper, or other automated means or interface not provided by us to access our Services or to extract data;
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
    llms_txt_url: null
    x-probed: https://libertyx.com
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
name: LibertyX
provenance_date: '2026-11-09'
provider_name: LibertyX
provider_slug: libertyx
slug: libertyx-ai-preferences
source_date: '2026-11-09'
source_filename: libertyx-ai-preferences.yml
source_heading: AI Preferences
source_page: https://libertyx.com/docs/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LibertyX\naid: libertyx\nurl: https://libertyx.com/docs/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, crawler, scraper, or other automated means or interface not provided by us to access\n    our Services or to extract data;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://libertyx.com\n"
source_yaml_url: https://artifacts.apis.io/libertyx/ai-preferences/libertyx-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from LibertyX's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
