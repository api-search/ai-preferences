---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not intentionally facilitate automated or abusive access to the Services that artificially inflates CAPs usage
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Certain features, including AI-powered tools, may require consumption of ClickHelp AI Points (“CAPs”).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://clickhelp.com/llms.txt
    x-probed: https://clickhelp.com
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
name: ClickHelp
provenance_date: '2026-11-09'
provider_name: ClickHelp
provider_slug: clickhelp
slug: clickhelp-ai-preferences
source_date: '2026-11-09'
source_filename: clickhelp-ai-preferences.yml
source_heading: AI Preferences
source_page: https://clickhelp.com/legal/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ClickHelp\naid: clickhelp\nurl: https://clickhelp.com/legal/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Certain features, including AI-powered tools, may require consumption of ClickHelp AI Points (“CAPs”).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not intentionally facilitate automated or abusive access to the Services that artificially inflates\n    CAPs usage\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://clickhelp.com/llms.txt\n  x-probed: https://clickhelp.com\n"
source_yaml_url: https://artifacts.apis.io/clickhelp/ai-preferences/clickhelp-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from ClickHelp's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Documentation
- Artificial Intelligence
- Software-as-a-Service
- Technical Writing
---
