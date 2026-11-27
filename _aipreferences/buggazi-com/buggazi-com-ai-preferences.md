---
api_specs:
- filename: buggazi-com-openapi-generated.yml
  format: yaml
  label: Buggazi API
  slug: buggazi-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buggazi-com/openapi/_ae-authored/buggazi-com-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: AI agents may create bug reports, update features, manage sprints, and perform other operations within the scope of their Tenant's workspace and subscription plan.
  agent_onboarding:
    stance: conditional
    text: AI agents are automated clients that interact with the Platform programmatically via API keys on behalf of a Tenant.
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
    llms_txt_url: https://buggazi.com/llms.txt
    x-probed: https://buggazi.com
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
name: Buggazi
provenance_date: '2026-11-09'
provider_name: Buggazi
provider_slug: buggazi-com
slug: buggazi-com-ai-preferences
source_date: '2026-11-09'
source_filename: buggazi-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://buggazi.com/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Buggazi\naid: buggazi-com\nurl: https://buggazi.com/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: AI agents are automated clients that interact with the Platform programmatically via API keys on behalf\n    of a Tenant.\nagent_actions:\n  stance: conditional\n  text: AI agents may create bug reports, update features, manage sprints, and perform other operations within the\n    scope of their Tenant's workspace and subscription plan.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://buggazi.com/llms.txt\n  x-probed: https://buggazi.com\n"
source_yaml_url: https://artifacts.apis.io/buggazi-com/ai-preferences/buggazi-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Buggazi's own page on 2026-11-09.
synthetic: false
tags:
- Project Management
- Bug Tracking
- Sprint Planning
- AI Coding Agents
- Collaboration
---
