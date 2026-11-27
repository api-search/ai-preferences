---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: To scrape, systematically extract, copy, mirror, or reproduce the CallerKit database or substantial portions of the Services without prior written authorization.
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
    content_signals: true
    llms_txt_url: null
    x-probed: https://caller-kit.com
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
name: caller-kit-com
provenance_date: '2026-11-09'
provider_name: caller-kit-com
provider_slug: caller-kit-com
slug: caller-kit-com-ai-preferences
source_date: '2026-11-09'
source_filename: caller-kit-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://caller-kit.com/page/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: caller-kit-com\naid: caller-kit-com\nurl: https://caller-kit.com/page/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: To scrape, systematically extract, copy, mirror, or reproduce the CallerKit database or substantial portions\n    of the Services without prior written authorization.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://caller-kit.com\n"
source_yaml_url: https://artifacts.apis.io/caller-kit-com/ai-preferences/caller-kit-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from caller-kit-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Phone Lookup
- Caller ID
- Data Enrichment
---
