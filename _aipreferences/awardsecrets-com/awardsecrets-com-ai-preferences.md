---
api_specs:
- filename: awardsecrets-com-api-php-api-openapi.yml
  format: yaml
  label: AwardSecrets Api.php API
  slug: awardsecrets-com-api-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardsecrets-com/openapi/awardsecrets-com-api-php-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated means to access the Service in a way that degrades it for others
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: providing the Output as context to your own AI assistants and agents when answering your users' requests.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://awardsecrets.com/llms.txt
    x-probed: https://awardsecrets.com
  train_ai:
    stance: prohibited
    text: use it to build or train a competing award-availability product or model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AwardSecrets
provenance_date: '2026-11-09'
provider_name: AwardSecrets
provider_slug: awardsecrets-com
slug: awardsecrets-com-ai-preferences
source_date: '2026-11-09'
source_filename: awardsecrets-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://awardsecrets.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AwardSecrets\naid: awardsecrets-com\nurl: https://awardsecrets.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use it to build or train a competing award-availability product or model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: providing the Output as context to your own AI assistants and agents when answering your users' requests.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated means to access the Service in a way that degrades it for others\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://awardsecrets.com/llms.txt\n  x-probed: https://awardsecrets.com\n"
source_yaml_url: https://artifacts.apis.io/awardsecrets-com/ai-preferences/awardsecrets-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from AwardSecrets's own page on 2026-11-09.
synthetic: false
tags:
- Travel
- Awards
- Flights
- Points
- Company
---
