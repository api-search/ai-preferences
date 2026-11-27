---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: collect information about our services or users in any unauthorized manner
  agent_onboarding:
    stance: conditional
    text: create accounts for our Services through unauthorized or automated means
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
    llms_txt_url: https://hydrahost.com/llms.txt
    x-probed: https://hydrahost.com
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
name: Hydrahost
provenance_date: '2026-11-09'
provider_name: Hydrahost
provider_slug: hydrahost
slug: hydrahost-ai-preferences
source_date: '2026-11-09'
source_filename: hydrahost-ai-preferences.yml
source_heading: AI Preferences
source_page: https://hydrahost.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hydrahost\naid: hydrahost\nurl: https://hydrahost.com/legal/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: create accounts for our Services through unauthorized or automated means\nagent_actions:\n  stance: conditional\n  text: collect information about our services or users in any unauthorized manner\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://hydrahost.com/llms.txt\n  x-probed: https://hydrahost.com\n"
source_yaml_url: https://artifacts.apis.io/hydrahost/ai-preferences/hydrahost-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Hydrahost's own page on 2026-11-09.
synthetic: false
tags:
- Company
- GPU Cloud
- Bare Metal
- Artificial Intelligence
- Machine Learning
- Cloud Infrastructure
- Compute
- Neocloud
---
