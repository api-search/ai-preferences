---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated data collection (parsing, scraping), bulk export, and circumvention of technical limits outside the Platform's official API are prohibited.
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
    llms_txt_url: https://betafinds.com/llms.txt
    x-probed: https://betafinds.com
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
name: BetaFinds
provenance_date: '2026-11-09'
provider_name: BetaFinds
provider_slug: betafinds-com
slug: betafinds-com-ai-preferences
source_date: '2026-11-09'
source_filename: betafinds-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://betafinds.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BetaFinds\naid: betafinds-com\nurl: https://betafinds.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Automated data collection (parsing, scraping), bulk export, and circumvention of technical limits outside\n    the Platform's official API are prohibited.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://betafinds.com/llms.txt\n  x-probed: https://betafinds.com\n"
source_yaml_url: https://artifacts.apis.io/betafinds-com/ai-preferences/betafinds-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from BetaFinds's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Startups
- Platform
- Community
- Discovery
---
