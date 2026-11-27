---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access or attempt to access the Services by any means other than the interface that RealNetworks has provided or authorized;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: By uploading Your photos to MixMe, You acknowledge and agree with the processing of Your images by RealNetworks and its service providers OpenAI, Google Vertex AI and/or Microsoft Azure AI Vision for the purposes of delivering the services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.realnetworks.com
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
name: RealNetworks
provenance_date: '2026-11-10'
provider_name: RealNetworks
provider_slug: realnetworks
slug: realnetworks-ai-preferences
source_date: '2026-11-10'
source_filename: realnetworks-ai-preferences.yml
source_heading: AI Preferences
source_page: https://realnetworks.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RealNetworks\naid: realnetworks\nurl: https://realnetworks.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: By uploading Your photos to MixMe, You acknowledge and agree with the processing of Your images by RealNetworks\n    and its service providers OpenAI, Google Vertex AI and/or Microsoft Azure AI Vision for the purposes of delivering\n    the services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Access or attempt to access the Services\
  \ by any means other than the interface that RealNetworks has provided\n    or authorized;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.realnetworks.com\n"
source_yaml_url: https://artifacts.apis.io/realnetworks/ai-preferences/realnetworks-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from RealNetworks's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Facial Recognition
- Computer Vision
- Messaging Security
- CPaaS
- Gaming
- Media
- Artificial Intelligence
---
