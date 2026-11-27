---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated methods to use the Site or Services, or otherwise use the methods that interfere with, disable, disrupt, impair or create an undue burden on the networks or services that support this Site.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://mewe.com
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
name: MeWe
provenance_date: '2026-11-10'
provider_name: MeWe
provider_slug: mewe
slug: mewe-ai-preferences
source_date: '2026-11-10'
source_filename: mewe-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mewe.com/cms/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MeWe\naid: mewe\nurl: https://mewe.com/cms/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated methods to use the Site or Services, or otherwise use the methods that interfere with, disable,\n    disrupt, impair or create an undue burden on the networks or services that support this Site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals:\
  \ null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://mewe.com\n"
source_yaml_url: https://artifacts.apis.io/mewe/ai-preferences/mewe-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from MeWe's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Social
- Privacy
- Networking
- Communications
---
