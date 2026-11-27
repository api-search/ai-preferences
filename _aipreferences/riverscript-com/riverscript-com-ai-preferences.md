---
api_specs:
- filename: riverscript-com-openapi-generated.yml
  format: yaml
  label: riverscript-com API
  slug: riverscript-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riverscript-com/openapi/_ae-authored/riverscript-com-openapi-generated.yml
claim_count: 5
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Engage in any automated use of the system, such as using data mining, robots, or similar data gathering and extraction tools, other than through our official API or MCP server in accordance with their documentation.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You grant us a limited, non-exclusive license to process, store, and transmit your content solely for the purpose of providing the Services to you, including transcription, AI-powered features, and related processing
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://riverscript.com/llms.txt
    x-probed: https://riverscript.com
  train_ai:
    stance: prohibited
    text: We do not use your content, transcriptions, or any output derived from them to train or fine-tune AI models.
  train_genai:
    stance: prohibited
    text: We do not use your content, transcriptions, or any output derived from them to train or fine-tune AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: riverscript-com
provenance_date: '2026-11-10'
provider_name: riverscript-com
provider_slug: riverscript-com
slug: riverscript-com-ai-preferences
source_date: '2026-11-10'
source_filename: riverscript-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://riverscript.com/docs/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: riverscript-com\naid: riverscript-com\nurl: https://riverscript.com/docs/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your content, transcriptions, or any output derived from them to train or fine-tune AI models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your content, transcriptions, or any output derived from them to train or fine-tune AI models.\nai_use:\n  stance: allowed\n  text: You grant us a limited, non-exclusive license to process, store, and transmit your content solely for the\n    purpose of providing the Services to you, including\
  \ transcription, AI-powered features, and related processing\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: conditional\n  text: Engage in any automated use of the system, such as using data mining, robots, or similar data gathering\n    and extraction tools, other than through our official API or MCP server in accordance with their documentation.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://riverscript.com/llms.txt\n  x-probed: https://riverscript.com\n"
source_yaml_url: https://artifacts.apis.io/riverscript-com/ai-preferences/riverscript-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 5 quoted statements, read from riverscript-com's own page on 2026-11-10.
synthetic: false
tags:
- Audio
- Transcription
- Artificial Intelligence
- Video
- Software-as-a-Service
---
