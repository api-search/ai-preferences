---
api_specs:
- filename: yoodli-multi-org-management-api-openapi.yml
  format: yaml
  label: Yoodli Multi Org Management API
  slug: yoodli-multi-org-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoodli/openapi/yoodli-multi-org-management-api-openapi.yml
- filename: yoodli-organization-user-management-api-openapi.yml
  format: yaml
  label: Yoodli Organization User Management API
  slug: yoodli-organization-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoodli/openapi/yoodli-organization-user-management-api-openapi.yml
- filename: yoodli-speech-api-openapi.yml
  format: yaml
  label: Yoodli Speech API
  slug: yoodli-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoodli/openapi/yoodli-speech-api-openapi.yml
- filename: yoodli-user-group-management-api-openapi.yml
  format: yaml
  label: Yoodli User Group Management API
  slug: yoodli-user-group-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoodli/openapi/yoodli-user-group-management-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access the Website for any purpose, including monitoring or copying any of the material on the Website.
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
    llms_txt_url: https://yoodli.ai/llms.txt
    x-probed: https://yoodli.ai
  train_ai:
    stance: allowed
    text: Yoodli may use Contributed Material to improve or operate the Website (for example, to train models and improve our systems)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Yoodli
provenance_date: '2026-11-10'
provider_name: Yoodli
provider_slug: yoodli
slug: yoodli-ai-preferences
source_date: '2026-11-10'
source_filename: yoodli-ai-preferences.yml
source_heading: AI Preferences
source_page: https://yoodli.ai/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Yoodli\naid: yoodli\nurl: https://yoodli.ai/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Yoodli may use Contributed Material to improve or operate the Website (for example, to train models and\n    improve our systems)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means to access the Website for any purpose,\n    including monitoring or copying any of the material on the Website.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://yoodli.ai/llms.txt\n  x-probed: https://yoodli.ai\n"
source_yaml_url: https://artifacts.apis.io/yoodli/ai-preferences/yoodli-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Yoodli's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Communications
- Coaching
- Learning and Development
- Sales Enablement
- Speech Analysis
- Human Resources
- Enterprise Software
- Software-as-a-Service
---
