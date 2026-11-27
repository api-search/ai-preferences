---
api_specs:
- filename: university-of-maryland-college-park-art-api-openapi.yml
  format: yaml
  label: University of Maryland College Park Art API
  slug: university-of-maryland-college-park-art-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-maryland-college-park/openapi/university-of-maryland-college-park-art-api-openapi.yml
- filename: university-of-maryland-college-park-makerspace-api-openapi.yml
  format: yaml
  label: University of Maryland College Park Makerspace API
  slug: university-of-maryland-college-park-makerspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-maryland-college-park/openapi/university-of-maryland-college-park-makerspace-api-openapi.yml
- filename: university-of-maryland-college-park-mckeldin-api-openapi.yml
  format: yaml
  label: University of Maryland College Park Mckeldin API
  slug: university-of-maryland-college-park-mckeldin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-maryland-college-park/openapi/university-of-maryland-college-park-mckeldin-api-openapi.yml
- filename: university-of-maryland-college-park-mspal-api-openapi.yml
  format: yaml
  label: University of Maryland College Park Mspal API
  slug: university-of-maryland-college-park-mspal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-maryland-college-park/openapi/university-of-maryland-college-park-mspal-api-openapi.yml
- filename: university-of-maryland-college-park-stem-api-openapi.yml
  format: yaml
  label: University of Maryland College Park Stem API
  slug: university-of-maryland-college-park-stem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-maryland-college-park/openapi/university-of-maryland-college-park-stem-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: conditional
    text: individuals intending to use UMD credentials to access or purchase products or tools with GenAI functionality should contact the Division of IT at itsupport@umd.edu before signing up.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: UMD reserves the right to access and review prompts, outputs, or other information from GenAI tools—similar to any other IT system or platform provided by UMD—for purposes such as monitoring for and flagging inappropriate content, improving model performance
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.umd.edu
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
name: University of Maryland College Park
provenance_date: '2026-11-10'
provider_name: University of Maryland College Park
provider_slug: university-of-maryland-college-park
slug: university-of-maryland-college-park-ai-preferences
source_date: '2026-11-10'
source_filename: university-of-maryland-college-park-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ai.umd.edu/resources-guidelines/guidelines-for-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of Maryland College Park\naid: university-of-maryland-college-park\nurl: https://ai.umd.edu/resources-guidelines/guidelines-for-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: UMD reserves the right to access and review prompts, outputs, or other information from GenAI tools—similar\n    to any other IT system or platform provided by UMD—for purposes such as monitoring for and flagging inappropriate\n    content, improving model performance\nagent_onboarding:\n  stance: conditional\n\
  \  text: individuals intending to use UMD credentials to access or purchase products or tools with GenAI functionality\n    should contact the Division of IT at itsupport@umd.edu before signing up.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.umd.edu\n"
source_yaml_url: https://artifacts.apis.io/university-of-maryland-college-park/ai-preferences/university-of-maryland-college-park-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
summary_line: 2 quoted statements, read from University of Maryland College Park's own page on 2026-11-10.
synthetic: false
tags:
- University
- Higher Education
- Education
- United States
- Maryland
- Public Research University
- Land Grant
- Big Ten
- Library
- Research Data
- Digital Collections
- Identity Federation
- OAI-PMH
- Open Data
- Geospatial
---
