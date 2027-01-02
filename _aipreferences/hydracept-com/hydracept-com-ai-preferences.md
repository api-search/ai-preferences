---
api_specs:
- filename: hydracept-com-public-api-api-openapi.yml
  format: yaml
  label: hydracept-com Public API
  slug: hydracept-com-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydracept-com/openapi/hydracept-com-public-api-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Those providers may process Inputs and Output as subprocessors or independent service providers under their own applicable terms and privacy commitments.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://hydracept.com/llms.txt
    x-probed: https://hydracept.com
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
name: hydracept-com
provenance_date: '2026-11-09'
provider_name: hydracept-com
provider_slug: hydracept-com
slug: hydracept-com-ai-preferences
source_date: '2026-11-09'
source_filename: hydracept-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://hydracept.com/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: hydracept-com\naid: hydracept-com\nurl: https://hydracept.com/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Those providers may process Inputs and Output as subprocessors or independent service providers under their\n    own applicable terms and privacy commitments.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://hydracept.com/llms.txt\n  x-probed: https://hydracept.com\n"
source_yaml_url: https://artifacts.apis.io/hydracept-com/ai-preferences/hydracept-com-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from hydracept-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- External Capabilities
- Durable Jobs
- Billing
---
