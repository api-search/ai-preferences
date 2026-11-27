---
api_specs:
- filename: citefiles-com-openapi-generated.yml
  format: yaml
  label: Cite Files API
  slug: citefiles-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citefiles-com/openapi/_ae-authored/citefiles-com-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Do not automate the service to run at a volume that would burden the sites being scanned, or us.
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
    ai_txt_url: https://citefiles.com/ai.txt
    aipref_header: false
    content_signals: true
    llms_txt_url: https://citefiles.com/llms.txt
    x-probed: https://citefiles.com
  train_ai:
    stance: prohibited
    text: we do not republish, resell or train on them
  train_genai:
    stance: prohibited
    text: we do not republish, resell or train on them
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cite Files
provenance_date: '2026-11-09'
provider_name: Cite Files
provider_slug: citefiles-com
slug: citefiles-com-ai-preferences
source_date: '2026-11-09'
source_filename: citefiles-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://citefiles.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cite Files\naid: citefiles-com\nurl: https://citefiles.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: we do not republish, resell or train on them\ntrain_genai:\n  stance: prohibited\n  text: we do not republish, resell or train on them\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Do not automate the service to run at a volume that would burden the sites being scanned, or us.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ true\n  ai_txt_url: https://citefiles.com/ai.txt\n  llms_txt_url: https://citefiles.com/llms.txt\n  x-probed: https://citefiles.com\n"
source_yaml_url: https://artifacts.apis.io/citefiles-com/ai-preferences/citefiles-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Cite Files's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Crawling
- Accessibility
- Open Source
---
