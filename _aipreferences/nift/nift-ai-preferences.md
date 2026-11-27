---
api_specs:
- filename: nift-customers-api-openapi.yml
  format: yaml
  label: NIFT Customers API
  slug: nift-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nift/openapi/nift-customers-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: you grant Nift the right to access, index, cache, analyze or crawl the content available through your domains, webpages or URLs
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: you authorize Nift to use Inputs to format, select, optimize or generate Outputs, placements, settings or Destinations on your behalf.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.gonift.com
  train_ai:
    stance: allowed
    text: including using the Inputs for model training, evaluation, testing, and analytics.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: NIFT
provenance_date: '2026-11-10'
provider_name: NIFT
provider_slug: nift
slug: nift-ai-preferences
source_date: '2026-11-10'
source_filename: nift-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.gonift.com/business/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: NIFT\naid: nift\nurl: https://www.gonift.com/business/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: including using the Inputs for model training, evaluation, testing, and analytics.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: you authorize Nift to use Inputs to format, select, optimize or generate Outputs, placements, settings or\n    Destinations on your behalf.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: you grant Nift the right to access, index, cache, analyze or crawl the\
  \ content available through your domains,\n    webpages or URLs\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.gonift.com\n"
source_yaml_url: https://artifacts.apis.io/nift/ai-preferences/nift-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from NIFT's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Marketing
- Gifting
- Customer Acquisition
- Loyalty
- Rewards
- SDK
- Partners
---
