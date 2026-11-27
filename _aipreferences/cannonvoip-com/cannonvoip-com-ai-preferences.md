---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: These features currently use outside AI service providers to process content such as call audio, transcripts, and messages.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://cannonvoip.com/llms.txt
    x-probed: https://cannonvoip.com
  train_ai:
    stance: prohibited
    text: they have agreed not to train their models on it
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cannon VoIP
provenance_date: '2026-11-09'
provider_name: Cannon VoIP
provider_slug: cannonvoip-com
slug: cannonvoip-com-ai-preferences
source_date: '2026-11-09'
source_filename: cannonvoip-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cannonvoip.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cannon VoIP\naid: cannonvoip-com\nurl: https://cannonvoip.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: they have agreed not to train their models on it\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: These features currently use outside AI service providers to process content such as call audio, transcripts,\n    and messages.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cannonvoip.com/llms.txt\n  x-probed: https://cannonvoip.com\n"
source_yaml_url: https://artifacts.apis.io/cannonvoip-com/ai-preferences/cannonvoip-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Cannon VoIP's own page on 2026-11-09.
synthetic: false
tags:
- VoIP
- Business Communications
- Cloud Phone System
- US
- Software-as-a-Service
---
