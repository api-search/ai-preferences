---
api_specs:
- filename: hinge-openapi-generated.yml
  format: yaml
  label: Hinge API
  slug: hinge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hinge/openapi/_ae-authored/hinge-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, crawler, site search/retrieval application, proxy or other manual or automatic device, method or process to access, retrieve, index, "data mine," or in any way reproduce or circumvent the navigational structure or presentation of our Services or its contents
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: Use any robot, crawler, site search/retrieval application, proxy or other manual or automatic device, method or process to access, retrieve, index
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://hinge.co
  train_ai:
    stance: conditional
    text: we may analyze, access, store, and use Your Content, including messages and other communications, to monitor, develop, personalize, and improve our Services, including through the use of machine learning and other automated technologies, in accordance with applicable law.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Hinge
provenance_date: '2026-11-09'
provider_name: Hinge
provider_slug: hinge
slug: hinge-ai-preferences
source_date: '2026-11-09'
source_filename: hinge-ai-preferences.yml
source_heading: AI Preferences
source_page: https://hinge.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hinge\naid: hinge\nurl: https://hinge.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may analyze, access, store, and use Your Content, including messages and other communications, to monitor,\n    develop, personalize, and improve our Services, including through the use of machine learning and other automated\n    technologies, in accordance with applicable law.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: Use any robot, crawler, site search/retrieval application, proxy or other manual or automatic device, method\n\
  \    or process to access, retrieve, index\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, crawler, site search/retrieval application, proxy or other manual or automatic device, method\n    or process to access, retrieve, index, \"data mine,\" or in any way reproduce or circumvent the navigational structure\n    or presentation of our Services or its contents\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://hinge.co\n"
source_yaml_url: https://artifacts.apis.io/hinge/ai-preferences/hinge-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Hinge's own page on 2026-11-09.
synthetic: false
tags:
- Dating
- Relationships
- Consumer App
- Mobile
- Match Group
- Social
---
