---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Don’t use automated tools to submit queries or posts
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
    llms_txt_url: https://elementor.com/llms.txt
    x-probed: https://elementor.com
  train_ai:
    stance: conditional
    text: Elementor may collect, create, process, transmit, store, use, and disclose aggregated and de-identified data derived from your use of the Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Elementor
provenance_date: '2026-11-09'
provider_name: Elementor
provider_slug: elementor
slug: elementor-ai-preferences
source_date: '2026-11-09'
source_filename: elementor-ai-preferences.yml
source_heading: AI Preferences
source_page: https://elementor.com/terms/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Elementor\naid: elementor\nurl: https://elementor.com/terms/tos/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Elementor may collect, create, process, transmit, store, use, and disclose aggregated and de-identified\n    data derived from your use of the Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Don’t use automated tools to submit queries or posts\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://elementor.com/llms.txt\n  x-probed: https://elementor.com\n"
source_yaml_url: https://artifacts.apis.io/elementor/ai-preferences/elementor-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Elementor's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Website Builder
- WordPress
- Page Builder
- No-Code
- Web Design
- CMS
- Developer Tools
- Widgets
- Extensibility
---
