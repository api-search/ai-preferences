---
api_specs:
- filename: lingk-openapi-generated.yml
  format: yaml
  label: Lingk API
  slug: lingk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lingk/openapi/_ae-authored/lingk-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (ii) using any automated system, including without limitation “robots,” “spiders,” “offline readers,” etc., to access the Service in a manner that sends more request messages to our servers than a human can reasonably produce in the same period of time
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
    llms_txt_url: null
    x-probed: https://lingk.io
  train_ai:
    stance: prohibited
    text: We shall use and process Customer Data solely for the purpose of providing the Services under this Agreement
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Lingk
provenance_date: '2026-11-09'
provider_name: Lingk
provider_slug: lingk
slug: lingk-ai-preferences
source_date: '2026-11-09'
source_filename: lingk-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.lingk.io/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Lingk\naid: lingk\nurl: https://www.lingk.io/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We shall use and process Customer Data solely for the purpose of providing the Services under this Agreement\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (ii) using any automated system, including without limitation “robots,” “spiders,” “offline readers,” etc.,\n    to access the Service in a manner that sends more request messages to our\
  \ servers than a human can reasonably\n    produce in the same period of time\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://lingk.io\n"
source_yaml_url: https://artifacts.apis.io/lingk/ai-preferences/lingk-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Lingk's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data Integration
- iPaaS
- Automation
- Artificial Intelligence
---
