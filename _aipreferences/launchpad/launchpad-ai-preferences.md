---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: When accessing feeds from a script, or screen-scraping, identify your application in the 'User-Agent' HTTP header.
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
    aipref_header: true
    content_signals: true
    llms_txt_url: null
    x-probed: https://launchpad.net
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
name: Launchpad
provenance_date: '2026-11-09'
provider_name: Launchpad
provider_slug: launchpad
slug: launchpad-ai-preferences
source_date: '2026-11-09'
source_filename: launchpad-ai-preferences.yml
source_heading: AI Preferences
source_page: https://canonical.com/legal/launchpad-terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Launchpad\naid: launchpad\nurl: https://canonical.com/legal/launchpad-terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: When accessing feeds from a script, or screen-scraping, identify your application in the 'User-Agent' HTTP\n    header.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: true\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://launchpad.net\n"
source_yaml_url: https://artifacts.apis.io/launchpad/ai-preferences/launchpad-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Launchpad's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Collaboration
- Open Source
- Bug Tracking
- Code Hosting
---
