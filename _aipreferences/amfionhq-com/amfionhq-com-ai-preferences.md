---
api_specs:
- filename: amfionhq-com-fleet-api-openapi.yml
  format: yaml
  label: amfionhq-com Fleet API
  slug: amfionhq-com-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amfionhq-com/openapi/amfionhq-com-fleet-api-openapi.yml
- filename: amfionhq-com-tenants-api-openapi.yml
  format: yaml
  label: amfionhq-com Tenants API
  slug: amfionhq-com-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amfionhq-com/openapi/amfionhq-com-tenants-api-openapi.yml
- filename: amfionhq-com-tools-api-openapi.yml
  format: yaml
  label: amfionhq-com Tools API
  slug: amfionhq-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amfionhq-com/openapi/amfionhq-com-tools-api-openapi.yml
- filename: amfionhq-com-usage-api-openapi.yml
  format: yaml
  label: amfionhq-com Usage API
  slug: amfionhq-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amfionhq-com/openapi/amfionhq-com-usage-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated scripts, bots, or scrapers to access the Service (except through our provided APIs and embed features)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The booking assistant uses artificial intelligence to generate conversational responses
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://amfionhq.com/llms.txt
    x-probed: https://amfionhq.com
  train_ai:
    stance: prohibited
    text: conversation data they process is not used to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: amfionhq-com
provenance_date: '2026-11-09'
provider_name: amfionhq-com
provider_slug: amfionhq-com
slug: amfionhq-com-ai-preferences
source_date: '2026-11-09'
source_filename: amfionhq-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://amfionhq.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: amfionhq-com\naid: amfionhq-com\nurl: https://amfionhq.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: conversation data they process is not used to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The booking assistant uses artificial intelligence to generate conversational responses\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated scripts, bots, or scrapers to access the Service (except through our provided APIs and embed\n    features)\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://amfionhq.com/llms.txt\n  x-probed: https://amfionhq.com\n"
source_yaml_url: https://artifacts.apis.io/amfionhq-com/ai-preferences/amfionhq-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from amfionhq-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Front Desk
- Booking
- Automation
---
