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
    stance: conditional
    text: Sherpa may utilize third-party artificial intelligence systems to enhance our services, including but not limited to data analysis, application processing, fraud detection, document verification, and customer support automation.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.joinsherpa.com/llms.txt
    x-probed: https://joinsherpa.com
  train_ai:
    stance: prohibited
    text: Sherpa does not use identifiable customer conversation data to train machine learning models or AI systems.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sherpa
provenance_date: '2026-11-09'
provider_name: Sherpa
provider_slug: joinsherpa-com
slug: joinsherpa-com-ai-preferences
source_date: '2026-11-09'
source_filename: joinsherpa-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.joinsherpa.com/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sherpa\naid: joinsherpa-com\nurl: https://www.joinsherpa.com/terms-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Sherpa does not use identifiable customer conversation data to train machine learning models or AI systems.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Sherpa may utilize third-party artificial intelligence systems to enhance our services, including but not\n    limited to data analysis, application processing, fraud detection, document verification, and customer support\n    automation.\nagent_onboarding:\n  stance:\
  \ unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.joinsherpa.com/llms.txt\n  x-probed: https://joinsherpa.com\n"
source_yaml_url: https://artifacts.apis.io/joinsherpa-com/ai-preferences/joinsherpa-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Sherpa's own page on 2026-11-09.
synthetic: false
tags:
- Travel
- E Visa
- Airlines
- Travel Tech
---
