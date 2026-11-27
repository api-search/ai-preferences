---
api_specs:
- filename: regal-reporting-webhooks-asyncapi.yml
  format: yaml
  label: Regal Reporting Webhooks
  slug: regal-reporting-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/regal-ai/asyncapi/regal-reporting-webhooks-asyncapi.yml
- filename: regal-ai-campaigns-api-openapi.yml
  format: yaml
  label: Regal Campaigns API
  slug: regal-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regal-ai/openapi/regal-ai-campaigns-api-openapi.yml
- filename: regal-ai-dispositions-api-openapi.yml
  format: yaml
  label: Regal Dispositions API
  slug: regal-ai-dispositions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regal-ai/openapi/regal-ai-dispositions-api-openapi.yml
- filename: regal-ai-events-api-openapi.yml
  format: yaml
  label: Regal Events API
  slug: regal-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regal-ai/openapi/regal-ai-events-api-openapi.yml
- filename: regal-ai-messages-api-openapi.yml
  format: yaml
  label: Regal Messages API
  slug: regal-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regal-ai/openapi/regal-ai-messages-api-openapi.yml
- filename: regal-ai-users-api-openapi.yml
  format: yaml
  label: Regal Users API
  slug: regal-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regal-ai/openapi/regal-ai-users-api-openapi.yml
- filename: regal-ai-activephonenumbers-api-openapi.yml
  format: yaml
  label: Regal Active Phone Numbers API
  slug: regal-ai-activephonenumbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regal-ai/openapi/regal-ai-activephonenumbers-api-openapi.yml
- filename: regal-ai-brandedphonenumbers-api-openapi.yml
  format: yaml
  label: Regal Branded Phone Numbers API
  slug: regal-ai-brandedphonenumbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regal-ai/openapi/regal-ai-brandedphonenumbers-api-openapi.yml
- filename: regal-ai-businessprofiles-api-openapi.yml
  format: yaml
  label: Regal Business Profiles API
  slug: regal-ai-businessprofiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regal-ai/openapi/regal-ai-businessprofiles-api-openapi.yml
- filename: regal-ai-callhandoffs-api-openapi.yml
  format: yaml
  label: Regal Call Handoffs API
  slug: regal-ai-callhandoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regal-ai/openapi/regal-ai-callhandoffs-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: including by automated means (e.g., scraping or spidering).
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Data may be processed by AI Tools used to provide the Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.regal.ai/llms.txt
    x-probed: https://www.regal.ai
  train_ai:
    stance: conditional
    text: Data shall not be used by Regal to directly or indirectly train, refine, or otherwise improve AI Tools for the benefit of anyone butCustomer.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Regal
provenance_date: '2026-11-10'
provider_name: Regal
provider_slug: regal-ai
slug: regal-ai-ai-preferences
source_date: '2026-11-10'
source_filename: regal-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.regal.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Regal\naid: regal-ai\nurl: https://www.regal.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Data shall not be used by Regal to directly or indirectly train, refine, or otherwise improve AI Tools for\n    the benefit of anyone butCustomer.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Data may be processed by AI Tools used to provide the Services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: including by automated means (e.g., scraping or spidering).\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.regal.ai/llms.txt\n  x-probed: https://www.regal.ai\n"
source_yaml_url: https://artifacts.apis.io/regal-ai/ai-preferences/regal-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Regal's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- AI Agents
- Voice AI
- Contact Center
- Outbound Calling
- Inbound Calling
- Phone Agents
- SMS
- Chat
- WebRTC
- Conversation Intelligence
- Journey Orchestration
- Branded Caller ID
- CCaaS
- CPaaS
- Sales Dialer
- Customer Engagement
---
