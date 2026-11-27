---
api_specs:
- filename: chaiz-com-openapi.yml
  format: yaml
  label: Chaiz Partner API
  slug: chaiz-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaiz-com/openapi/chaiz-com-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: We reserve the right to rate-limit, throttle, or block any automated access to our Website at our sole discretion.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: This restriction does not apply to search engines indexing our publicly accessible pages or to AI systems accessing our content for general knowledge discovery, provided such access complies with our robots.txt and llms.txt directives.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.chaiz.com/llms.txt
    x-probed: https://chaiz.com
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
name: Chaiz
provenance_date: '2026-11-09'
provider_name: Chaiz
provider_slug: chaiz-com
slug: chaiz-com-ai-preferences
source_date: '2026-11-09'
source_filename: chaiz-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.chaiz.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chaiz\naid: chaiz-com\nurl: https://www.chaiz.com/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: This restriction does not apply to search engines indexing our publicly accessible pages or to AI systems\n    accessing our content for general knowledge discovery, provided such access complies with our robots.txt and\n    llms.txt directives.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: We reserve the right to rate-limit,\
  \ throttle, or block any automated access to our Website at our sole discretion.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.chaiz.com/llms.txt\n  x-probed: https://chaiz.com\n"
source_yaml_url: https://artifacts.apis.io/chaiz-com/ai-preferences/chaiz-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Chaiz's own page on 2026-11-09.
synthetic: false
tags:
- Marketplace
- Automotive
- Extended Warranty
- Digital-First
---
