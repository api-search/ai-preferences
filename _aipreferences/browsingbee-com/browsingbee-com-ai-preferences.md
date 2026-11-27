---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: We respect robots.txt and site owners’ opt-outs
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: it does not log in to sites, fill forms or make purchases
  ai_use:
    stance: allowed
    text: BrowsingBee passes them to your assistant for your own use
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.browsingbee.com/llms.txt
    x-probed: https://browsingbee.com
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
name: BrowsingBee
provenance_date: '2026-11-09'
provider_name: BrowsingBee
provider_slug: browsingbee-com
slug: browsingbee-com-ai-preferences
source_date: '2026-11-09'
source_filename: browsingbee-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.browsingbee.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BrowsingBee\naid: browsingbee-com\nurl: https://www.browsingbee.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: BrowsingBee passes them to your assistant for your own use\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: We respect robots.txt and site owners’ opt-outs\nagent_purchases:\n  stance: prohibited\n  text: it does not log in to sites, fill forms or make purchases\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.browsingbee.com/llms.txt\n  x-probed: https://browsingbee.com\n"
source_yaml_url: https://artifacts.apis.io/browsingbee-com/ai-preferences/browsingbee-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from BrowsingBee's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Browser
- Connector
- Claude
- ChatGPT
---
