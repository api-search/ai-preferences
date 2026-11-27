---
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.cobaltai.com/llms.txt
    x-probed: https://www.cobaltai.com
  train_ai:
    stance: conditional
    text: Cobalt may utilize data capture, analysis, and machine learning tools to extract, compile, synthesize and analyze data related to the Services Content and end-user activity
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cobalt Robotics
provenance_date: '2026-11-09'
provider_name: Cobalt Robotics
provider_slug: cobalt-robotics
slug: cobalt-robotics-ai-preferences
source_date: '2026-11-09'
source_filename: cobalt-robotics-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cobaltai.com/cobalt-ai-tos-1-10-25/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cobalt Robotics\naid: cobalt-robotics\nurl: https://www.cobaltai.com/cobalt-ai-tos-1-10-25/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Cobalt may utilize data capture, analysis, and machine learning tools to extract, compile, synthesize and\n    analyze data related to the Services Content and end-user activity\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.cobaltai.com/llms.txt\n  x-probed: https://www.cobaltai.com\n"
source_yaml_url: https://artifacts.apis.io/cobalt-robotics/ai-preferences/cobalt-robotics-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Cobalt Robotics's own page on 2026-11-09.
synthetic: false
tags:
- Security
- Artificial Intelligence
- Robotics
- Physical Security
- Enterprise
---
