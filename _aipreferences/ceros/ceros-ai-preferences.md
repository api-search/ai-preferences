---
api_specs:
- filename: ceros-accounts-api-openapi.yml
  format: yaml
  label: Ceros Accounts API
  slug: ceros-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceros/openapi/ceros-accounts-api-openapi.yml
- filename: ceros-embedcodes-api-openapi.yml
  format: yaml
  label: Ceros Embed Codes API
  slug: ceros-embedcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceros/openapi/ceros-embedcodes-api-openapi.yml
- filename: ceros-experience-api-openapi.yml
  format: yaml
  label: Ceros Experience API
  slug: ceros-experience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceros/openapi/ceros-experience-api-openapi.yml
- filename: ceros-experiencepage-api-openapi.yml
  format: yaml
  label: Ceros Experience Page API
  slug: ceros-experiencepage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceros/openapi/ceros-experiencepage-api-openapi.yml
- filename: ceros-folders-api-openapi.yml
  format: yaml
  label: Ceros Folders API
  slug: ceros-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceros/openapi/ceros-folders-api-openapi.yml
- filename: ceros-o-embed-api-openapi.yml
  format: yaml
  label: Ceros o Embed API
  slug: ceros-o-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceros/openapi/ceros-o-embed-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not, without our prior express written permission, use any high volume automated means (including but not limited to robots, spiders and scripts) to access the Ceros Subscription Service.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Customer’s use of AI Features is subject to the additional AI Features Terms and Conditions available at https://www.ceros.com/ai-features-terms-conditions/ .
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.ceros.com
  train_ai:
    stance: prohibited
    text: Ceros does not use Customer Data or Content to train third-party AI models or to provide services to other customers.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ceros
provenance_date: '2026-11-09'
provider_name: Ceros
provider_slug: ceros
slug: ceros-ai-preferences
source_date: '2026-11-09'
source_filename: ceros-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ceros.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ceros\naid: ceros\nurl: https://www.ceros.com/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Ceros does not use Customer Data or Content to train third-party AI models or to provide services to other\n    customers.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Customer’s use of AI Features is subject to the additional AI Features Terms and Conditions available at\n    https://www.ceros.com/ai-features-terms-conditions/ .\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text:\
  \ You shall not, without our prior express written permission, use any high volume automated means (including\n    but not limited to robots, spiders and scripts) to access the Ceros Subscription Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.ceros.com\n"
source_yaml_url: https://artifacts.apis.io/ceros/ai-preferences/ceros-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Ceros's own page on 2026-11-09.
synthetic: false
tags:
- Content Management
- Interactive Content
- Digital Experience
- Embed
- oEmbed
- CMS Integration
- Marketing
- Design
- No-Code
- Content Delivery
- Media and Publishing
- SDK
---
