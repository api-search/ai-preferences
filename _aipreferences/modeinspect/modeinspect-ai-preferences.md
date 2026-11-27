---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access the Services for any purpose, including monitoring or copying any of the material on the Services.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Modeinspect will use your User Content to generate feedback on, suggestions or other corrections to your code ("Output").
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://modeinspect.com/llms.txt
    x-probed: https://modeinspect.com
  train_ai:
    stance: conditional
    text: Modeinspect uses open-source project code to train our system.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Modeinspect
provenance_date: '2026-11-10'
provider_name: Modeinspect
provider_slug: modeinspect
slug: modeinspect-ai-preferences
source_date: '2026-11-10'
source_filename: modeinspect-ai-preferences.yml
source_heading: AI Preferences
source_page: https://modeinspect.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Modeinspect\naid: modeinspect\nurl: https://modeinspect.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Modeinspect uses open-source project code to train our system.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Modeinspect will use your User Content to generate feedback on, suggestions or other corrections to your\n    code (\"Output\").\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means to access the Services\
  \ for any purpose,\n    including monitoring or copying any of the material on the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://modeinspect.com/llms.txt\n  x-probed: https://modeinspect.com\n"
source_yaml_url: https://artifacts.apis.io/modeinspect/ai-preferences/modeinspect-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Modeinspect's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Applicative Saas
- Design
- Developer Tools
- Design Engineering
- Artificial Intelligence
- Design to Code
- UI Design
- Prototyping
---
