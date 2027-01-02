---
api_specs:
- filename: revnuvo-site-domain-api-openapi.yml
  format: yaml
  label: revnuvo-site Domain API
  slug: revnuvo-site-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revnuvo-site/openapi/revnuvo-site-domain-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to use the APIs to scrape, spam, or violate applicable laws.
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
    content_signals: true
    llms_txt_url: https://revnuvo.site/llms.txt
    x-probed: https://revnuvo.site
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
name: revnuvo-site
provenance_date: '2026-11-10'
provider_name: revnuvo-site
provider_slug: revnuvo-site
slug: revnuvo-site-ai-preferences
source_date: '2026-11-10'
source_filename: revnuvo-site-ai-preferences.yml
source_heading: AI Preferences
source_page: https://revnuvo.site/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: revnuvo-site\naid: revnuvo-site\nurl: https://revnuvo.site/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to use the APIs to scrape, spam, or violate applicable laws.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://revnuvo.site/llms.txt\n  x-probed: https://revnuvo.site\n"
source_yaml_url: https://artifacts.apis.io/revnuvo-site/ai-preferences/revnuvo-site-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from revnuvo-site's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Revenue
- Software-as-a-Service
- Billing
- Finance
---
