---
claim_count: 3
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
    stance: prohibited
    text: Use of the Recordings for automated analyses for the purpose of extracting information about patterns, trends or correlations is prohibited without a separate written agreement.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://artyfile.com/llms.txt
    x-probed: https://artyfile.com
  train_ai:
    stance: prohibited
    text: It is expressly prohibited to use the licensed Recordings—or parts thereof—as training data for the development, optimisation or operation of artificial intelligence algorithms
  train_genai:
    stance: prohibited
    text: particularly generative AI models for the creation of music, voices or sounds.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Artyfile
provenance_date: '2026-11-09'
provider_name: Artyfile
provider_slug: artyfile-com
slug: artyfile-com-ai-preferences
source_date: '2026-11-09'
source_filename: artyfile-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://artyfile.com/company/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Artyfile\naid: artyfile-com\nurl: https://artyfile.com/company/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: It is expressly prohibited to use the licensed Recordings—or parts thereof—as training data for the development,\n    optimisation or operation of artificial intelligence algorithms\ntrain_genai:\n  stance: prohibited\n  text: particularly generative AI models for the creation of music, voices or sounds.\nai_use:\n  stance: prohibited\n  text: Use of the Recordings for automated analyses for the purpose of extracting information about patterns, trends\n    or\
  \ correlations is prohibited without a separate written agreement.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://artyfile.com/llms.txt\n  x-probed: https://artyfile.com\n"
source_yaml_url: https://artifacts.apis.io/artyfile-com/ai-preferences/artyfile-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Artyfile's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Music Licensing
- Sync Licensing
- master use license
- orchestral recording
- music rights investment
---
