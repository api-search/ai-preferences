---
api_specs:
- filename: streamlit-apps-api-openapi.yml
  format: yaml
  label: Streamlit Apps API
  slug: streamlit-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlit/openapi/streamlit-apps-api-openapi.yml
- filename: streamlit-secrets-api-openapi.yml
  format: yaml
  label: Streamlit Secrets API
  slug: streamlit-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlit/openapi/streamlit-secrets-api-openapi.yml
- filename: streamlit-workspaces-api-openapi.yml
  format: yaml
  label: Streamlit Workspaces API
  slug: streamlit-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlit/openapi/streamlit-workspaces-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access or search the Streamlit Services or download materials from the Streamlit Services through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like)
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
    x-probed: https://streamlit.io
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
name: Streamlit
provenance_date: '2026-11-10'
provider_name: Streamlit
provider_slug: streamlit
slug: streamlit-ai-preferences
source_date: '2026-11-10'
source_filename: streamlit-ai-preferences.yml
source_heading: AI Preferences
source_page: https://streamlit.io/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Streamlit\naid: streamlit\nurl: https://streamlit.io/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access or search the Streamlit Services or download materials from the Streamlit Services through\n    the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data\n    mining tools or the like)\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://streamlit.io\n"
source_yaml_url: https://artifacts.apis.io/streamlit/ai-preferences/streamlit-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Streamlit's own page on 2026-11-10.
synthetic: false
tags:
- Data Science
- Machine Learning
- Open Source
- Python
- Web Applications
---
