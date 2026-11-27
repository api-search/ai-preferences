---
api_specs:
- filename: beliefstate-ai-access-api-openapi.yml
  format: yaml
  label: BeliefState Access API
  slug: beliefstate-ai-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beliefstate-ai/openapi/beliefstate-ai-access-api-openapi.yml
- filename: beliefstate-ai-beliefs-api-openapi.yml
  format: yaml
  label: BeliefState Beliefs API
  slug: beliefstate-ai-beliefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beliefstate-ai/openapi/beliefstate-ai-beliefs-api-openapi.yml
- filename: beliefstate-ai-brief-api-openapi.yml
  format: yaml
  label: BeliefState Brief API
  slug: beliefstate-ai-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beliefstate-ai/openapi/beliefstate-ai-brief-api-openapi.yml
- filename: beliefstate-ai-research-api-openapi.yml
  format: yaml
  label: BeliefState Research API
  slug: beliefstate-ai-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beliefstate-ai/openapi/beliefstate-ai-research-api-openapi.yml
- filename: beliefstate-ai-research-payments-api-openapi.yml
  format: yaml
  label: BeliefState Research payments API
  slug: beliefstate-ai-research-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beliefstate-ai/openapi/beliefstate-ai-research-payments-api-openapi.yml
- filename: beliefstate-ai-sources-api-openapi.yml
  format: yaml
  label: BeliefState Sources API
  slug: beliefstate-ai-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beliefstate-ai/openapi/beliefstate-ai-sources-api-openapi.yml
- filename: beliefstate-ai-tickers-api-openapi.yml
  format: yaml
  label: BeliefState Tickers API
  slug: beliefstate-ai-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beliefstate-ai/openapi/beliefstate-ai-tickers-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Probe, disrupt, overload, scrape, reverse engineer, or misuse the service except where law expressly permits.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You may use returned data as context for ordinary, non training model inference within that use.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://beliefstate.ai/llms.txt
    x-probed: https://beliefstate.ai
  train_ai:
    stance: prohibited
    text: or train, fine tune, or evaluate a machine learning model without written permission.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BeliefState
provenance_date: '2026-11-09'
provider_name: BeliefState
provider_slug: beliefstate-ai
slug: beliefstate-ai-ai-preferences
source_date: '2026-11-09'
source_filename: beliefstate-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://beliefstate.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BeliefState\naid: beliefstate-ai\nurl: https://beliefstate.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: or train, fine tune, or evaluate a machine learning model without written permission.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You may use returned data as context for ordinary, non training model inference within that use.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Probe, disrupt, overload, scrape, reverse engineer, or misuse the service except where law expressly permits.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://beliefstate.ai/llms.txt\n  x-probed: https://beliefstate.ai\n"
source_yaml_url: https://artifacts.apis.io/beliefstate-ai/ai-preferences/beliefstate-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from BeliefState's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Finance
- Research
- Analytics
- Platform
---
