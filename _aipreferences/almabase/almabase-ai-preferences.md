---
api_specs:
- filename: almabase-bought-ticket-api-openapi.yml
  format: yaml
  label: Almabase Bought Ticket API
  slug: almabase-bought-ticket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/almabase/openapi/almabase-bought-ticket-api-openapi.yml
- filename: almabase-event-agenda-api-openapi.yml
  format: yaml
  label: Almabase Event Agenda API
  slug: almabase-event-agenda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/almabase/openapi/almabase-event-agenda-api-openapi.yml
- filename: almabase-event-announcement-api-openapi.yml
  format: yaml
  label: Almabase Event Announcement API
  slug: almabase-event-announcement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/almabase/openapi/almabase-event-announcement-api-openapi.yml
- filename: almabase-event-api-openapi.yml
  format: yaml
  label: Almabase Event API
  slug: almabase-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/almabase/openapi/almabase-event-api-openapi.yml
- filename: almabase-event-auction-bidder-api-openapi.yml
  format: yaml
  label: Almabase Event Auction Bidder API
  slug: almabase-event-auction-bidder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/almabase/openapi/almabase-event-auction-bidder-api-openapi.yml
- filename: almabase-event-auction-statistic-api-openapi.yml
  format: yaml
  label: Almabase Event Auction Statistic API
  slug: almabase-event-auction-statistic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/almabase/openapi/almabase-event-auction-statistic-api-openapi.yml
- filename: almabase-event-contact-person-api-openapi.yml
  format: yaml
  label: Almabase Event Contact Person API
  slug: almabase-event-contact-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/almabase/openapi/almabase-event-contact-person-api-openapi.yml
- filename: almabase-event-discount-api-openapi.yml
  format: yaml
  label: Almabase Event Discount API
  slug: almabase-event-discount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/almabase/openapi/almabase-event-discount-api-openapi.yml
- filename: almabase-event-guest-api-openapi.yml
  format: yaml
  label: Almabase Event Guest API
  slug: almabase-event-guest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/almabase/openapi/almabase-event-guest-api-openapi.yml
- filename: almabase-event-image-api-openapi.yml
  format: yaml
  label: Almabase Event Image API
  slug: almabase-event-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/almabase/openapi/almabase-event-image-api-openapi.yml
- filename: almabase-event-invitee-api-openapi.yml
  format: yaml
  label: Almabase Event Invitee API
  slug: almabase-event-invitee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/almabase/openapi/almabase-event-invitee-api-openapi.yml
- filename: almabase-event-itinerary-api-openapi.yml
  format: yaml
  label: Almabase Event Itinerary API
  slug: almabase-event-itinerary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/almabase/openapi/almabase-event-itinerary-api-openapi.yml
- filename: almabase-event-registration-api-openapi.yml
  format: yaml
  label: Almabase Event Registration API
  slug: almabase-event-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/almabase/openapi/almabase-event-registration-api-openapi.yml
- filename: almabase-event-ticket-api-openapi.yml
  format: yaml
  label: Almabase Event Ticket API
  slug: almabase-event-ticket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/almabase/openapi/almabase-event-ticket-api-openapi.yml
- filename: almabase-gift-api-openapi.yml
  format: yaml
  label: Almabase Gift API
  slug: almabase-gift-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/almabase/openapi/almabase-gift-api-openapi.yml
- filename: almabase-guest-re-gift-api-openapi.yml
  format: yaml
  label: Almabase Guest Re Gift API
  slug: almabase-guest-re-gift-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/almabase/openapi/almabase-guest-re-gift-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use the Software and/ or Services in any manner beyond the scope of rights expressly granted to you in the Subscription Services Agreement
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
    llms_txt_url: https://www.almabase.com/llms.txt
    x-probed: https://almabase.com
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
name: Almabase
provenance_date: '2026-11-09'
provider_name: Almabase
provider_slug: almabase
slug: almabase-ai-preferences
source_date: '2026-11-09'
source_filename: almabase-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.almabase.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Almabase\naid: almabase\nurl: https://www.almabase.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://www.almabase.com/terms-of-use\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use the Software and/ or Services in any manner beyond the scope of rights expressly granted to you in the\n    Subscription Services Agreement\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.almabase.com/llms.txt\n  x-probed: https://almabase.com\n"
source_yaml_url: https://artifacts.apis.io/almabase/ai-preferences/almabase-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Almabase's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Alumni Engagement
- Fundraising
- Education
- Non-Profit
- CRM Integration
- Event
- Online Giving
- Advancement
---
