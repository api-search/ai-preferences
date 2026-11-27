---
api_specs:
- filename: liberate-innovations-events-api-openapi.yml
  format: yaml
  label: Liberate Innovations Events API
  slug: liberate-innovations-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liberate-innovations/openapi/liberate-innovations-events-api-openapi.yml
- filename: liberate-innovations-workflows-api-openapi.yml
  format: yaml
  label: Liberate Innovations Workflows API
  slug: liberate-innovations-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liberate-innovations/openapi/liberate-innovations-workflows-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using any automated system (other than any functionalities of the Services), including without limitation "robots," "spiders," "offline readers," etc., to access the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: we may share your User Content with third party services, including but not limited to OpenAI, L. L. C.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.liberateinc.com
  train_ai:
    stance: allowed
    text: to reproduce, modify, and otherwise access the User Content to train and otherwise modify the Services and other Liberate products or services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Liberate Innovations
provenance_date: '2026-11-09'
provider_name: Liberate Innovations
provider_slug: liberate-innovations
slug: liberate-innovations-ai-preferences
source_date: '2026-11-09'
source_filename: liberate-innovations-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.liberate.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Liberate Innovations\naid: liberate-innovations\nurl: https://www.liberate.ai/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: to reproduce, modify, and otherwise access the User Content to train and otherwise modify the Services and\n    other Liberate products or services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: we may share your User Content with third party services, including but not limited to OpenAI, L. L. C.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using any\
  \ automated system (other than any functionalities of the Services), including without limitation\n    \"robots,\" \"spiders,\" \"offline readers,\" etc., to access the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.liberateinc.com\n"
source_yaml_url: https://artifacts.apis.io/liberate-innovations/ai-preferences/liberate-innovations-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Liberate Innovations's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Insurance
- Insurtech
- Artificial Intelligence
- Voice AI
- Conversational AI
- Workflow Orchestration
- Claims Automation
- Integration
- Contact Center
---
