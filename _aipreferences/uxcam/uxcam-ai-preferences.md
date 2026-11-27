---
api_specs:
- filename: uxcam-events-api-openapi.yml
  format: yaml
  label: UXCam Events API
  slug: uxcam-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxcam/openapi/uxcam-events-api-openapi.yml
- filename: uxcam-sessions-api-openapi.yml
  format: yaml
  label: UXCam Sessions API
  slug: uxcam-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxcam/openapi/uxcam-sessions-api-openapi.yml
- filename: uxcam-users-api-openapi.yml
  format: yaml
  label: UXCam Users API
  slug: uxcam-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxcam/openapi/uxcam-users-api-openapi.yml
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
    text: We utilize AI technologies from the AI Providers to enhance user experience
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://uxcam.com/llms.txt
    x-probed: https://uxcam.com
  train_ai:
    stance: prohibited
    text: any data shared with them is not used to train or improve their AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: UXCam
provenance_date: '2026-11-10'
provider_name: UXCam
provider_slug: uxcam
slug: uxcam-ai-preferences
source_date: '2026-11-10'
source_filename: uxcam-ai-preferences.yml
source_heading: AI Preferences
source_page: https://help.uxcam.com/en/articles/10222767-terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: UXCam\naid: uxcam\nurl: https://help.uxcam.com/en/articles/10222767-terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: any data shared with them is not used to train or improve their AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We utilize AI technologies from the AI Providers to enhance user experience\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://uxcam.com/llms.txt\n  x-probed: https://uxcam.com\n"
source_yaml_url: https://artifacts.apis.io/uxcam/ai-preferences/uxcam-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from UXCam's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Product Analytics
- Session Replay
- Mobile Analytics
- Heatmaps
- User Experience
- Crash Reporting
---
