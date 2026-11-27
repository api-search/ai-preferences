---
api_specs:
- filename: avoca-analytics-v1-api-openapi.yml
  format: yaml
  label: Avoca Analytics (v1) API
  slug: avoca-analytics-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoca/openapi/avoca-analytics-v1-api-openapi.yml
- filename: avoca-calls-api-openapi.yml
  format: yaml
  label: Avoca Calls API
  slug: avoca-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoca/openapi/avoca-calls-api-openapi.yml
- filename: avoca-coach-api-openapi.yml
  format: yaml
  label: Avoca Coach API
  slug: avoca-coach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoca/openapi/avoca-coach-api-openapi.yml
- filename: avoca-leads-api-openapi.yml
  format: yaml
  label: Avoca Leads API
  slug: avoca-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoca/openapi/avoca-leads-api-openapi.yml
- filename: avoca-outbound-texting-api-openapi.yml
  format: yaml
  label: Avoca Outbound Texting API
  slug: avoca-outbound-texting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoca/openapi/avoca-outbound-texting-api-openapi.yml
- filename: avoca-scheduler-analytics-v0-api-openapi.yml
  format: yaml
  label: Avoca Scheduler Analytics (v0) API
  slug: avoca-scheduler-analytics-v0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoca/openapi/avoca-scheduler-analytics-v0-api-openapi.yml
- filename: avoca-sessions-bookings-api-openapi.yml
  format: yaml
  label: Avoca Sessions & Bookings API
  slug: avoca-sessions-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoca/openapi/avoca-sessions-bookings-api-openapi.yml
- filename: avoca-teams-api-openapi.yml
  format: yaml
  label: Avoca Teams API
  slug: avoca-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoca/openapi/avoca-teams-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use, or permit or facilitate others to use, the Site by automated electronic processes, “robots,” “spiders,” “scrapers,” “webcrawlers,” or other computer programs that monitor, copy, or download data or other content found on or accessed through the Site, whether current or archival.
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
    llms_txt_url: null
    x-probed: https://www.avoca.ai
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
name: Avoca
provenance_date: '2026-11-09'
provider_name: Avoca
provider_slug: avoca
slug: avoca-ai-preferences
source_date: '2026-11-09'
source_filename: avoca-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.avoca.ai/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Avoca\naid: avoca\nurl: https://www.avoca.ai/legal/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use, or permit or facilitate others to use, the Site by automated electronic processes, “robots,” “spiders,”\n    “scrapers,” “webcrawlers,” or other computer programs that monitor, copy, or download data or other content\n    found on or accessed through the Site, whether current\
  \ or archival.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.avoca.ai\n"
source_yaml_url: https://artifacts.apis.io/avoca/ai-preferences/avoca-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Avoca's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Voice AI
- Conversational AI
- Customer Service
- Contact Center
- Home Services
- Field Service Management
- Scheduling
- Analytics
- Webhook
- Enterprise API
---
