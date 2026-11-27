---
api_specs:
- filename: campaignstack-io-openapi-generated.yml
  format: yaml
  label: CampaignStack API
  slug: campaignstack-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/campaignstack-io/openapi/_ae-authored/campaignstack-io-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: probe, scrape, overload or reverse-engineer the Service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: drafts messages with AI models
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://campaignstack.io/llms.txt
    x-probed: https://campaignstack.io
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
name: CampaignStack
provenance_date: '2026-11-09'
provider_name: CampaignStack
provider_slug: campaignstack-io
slug: campaignstack-io-ai-preferences
source_date: '2026-11-09'
source_filename: campaignstack-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://campaignstack.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CampaignStack\naid: campaignstack-io\nurl: https://campaignstack.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: drafts messages with AI models\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: probe, scrape, overload or reverse-engineer the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://campaignstack.io/llms.txt\n  x-probed:\
  \ https://campaignstack.io\n"
source_yaml_url: https://artifacts.apis.io/campaignstack-io/ai-preferences/campaignstack-io-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from CampaignStack's own page on 2026-11-09.
synthetic: false
tags:
- Outbound Outreach
- LinkedIn sourcing
- B2B SaaS
---
