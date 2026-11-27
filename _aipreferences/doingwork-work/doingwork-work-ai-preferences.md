---
api_specs:
- filename: doingwork-work-status-api-openapi.yml
  format: yaml
  label: doingwork-work Status API
  slug: doingwork-work-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doingwork-work/openapi/doingwork-work-status-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'An agent can do these steps, within the access it was given:'
  agent_onboarding:
    stance: conditional
    text: It can do nothing in any shop until the shop's owner signs in on our page, types the agent's 6 digit code, picks the shop, and accepts the agent key terms.
  agent_purchases:
    stance: prohibited
    text: 'Some steps always need a person on a page we host, and an agent can never do them: signing a quote or document, paying, connecting Stripe'
  ai_use:
    stance: prohibited
    text: That AI does not run on your shop's data.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://doingwork.work/llms.txt
    x-probed: https://doingwork.work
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
name: doingwork-work
provenance_date: '2026-11-09'
provider_name: doingwork-work
provider_slug: doingwork-work
slug: doingwork-work-ai-preferences
source_date: '2026-11-09'
source_filename: doingwork-work-ai-preferences.yml
source_heading: AI Preferences
source_page: https://doingwork.work/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: doingwork-work\naid: doingwork-work\nurl: https://doingwork.work/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: That AI does not run on your shop's data.\nagent_onboarding:\n  stance: conditional\n  text: It can do nothing in any shop until the shop's owner signs in on our page, types the agent's 6 digit code,\n    picks the shop, and accepts the agent key terms.\nagent_actions:\n  stance: conditional\n  text: 'An agent can do these steps, within the access it was given:'\nagent_purchases:\n\
  \  stance: prohibited\n  text: 'Some steps always need a person on a page we host, and an agent can never do them: signing a quote or document,\n    paying, connecting Stripe'\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://doingwork.work/llms.txt\n  x-probed: https://doingwork.work\n"
source_yaml_url: https://artifacts.apis.io/doingwork-work/ai-preferences/doingwork-work-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from doingwork-work's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Field Service Management
- Invoicing
- Mobile
---
