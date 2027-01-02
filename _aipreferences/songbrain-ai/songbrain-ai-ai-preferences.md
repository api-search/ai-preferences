---
api_specs:
- filename: songbrain-ai-about-api-openapi.yml
  format: yaml
  label: songbrain-ai About API
  slug: songbrain-ai-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-about-api-openapi.yml
- filename: songbrain-ai-account-api-openapi.yml
  format: yaml
  label: songbrain-ai Account API
  slug: songbrain-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-account-api-openapi.yml
- filename: songbrain-ai-examples-no-key-api-openapi.yml
  format: yaml
  label: songbrain-ai Examples (no key) API
  slug: songbrain-ai-examples-no-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-examples-no-key-api-openapi.yml
- filename: songbrain-ai-songs-api-openapi.yml
  format: yaml
  label: songbrain-ai Songs API
  slug: songbrain-ai-songs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-songs-api-openapi.yml
- filename: songbrain-ai-webhooks-api-openapi.yml
  format: yaml
  label: songbrain-ai Webhooks API
  slug: songbrain-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-webhooks-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, mass-extract, or resell our data, models or analysis outputs without our prior written consent
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Songbrain's scores, classifications, "best moments" and recommendations are produced by automated analysis (audio feature extraction, machine-learning classifiers, and large language models for text-based interpretation).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.songbrain.ai/llms.txt
    x-probed: https://songbrain.ai
  train_ai:
    stance: conditional
    text: Anonymized analysis results may be used for training only if you explicitly opt in (see section 3(j) of the Privacy Policy).
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: songbrain-ai
provenance_date: '2026-11-10'
provider_name: songbrain-ai
provider_slug: songbrain-ai
slug: songbrain-ai-ai-preferences
source_date: '2026-11-10'
source_filename: songbrain-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.songbrain.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: songbrain-ai\naid: songbrain-ai\nurl: https://www.songbrain.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Anonymized analysis results may be used for training only if you explicitly opt in (see section 3(j) of\n    the Privacy Policy).\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Songbrain's scores, classifications, \"best moments\" and recommendations are produced by automated analysis\n    (audio feature extraction, machine-learning classifiers, and large language models for text-based interpretation).\nagent_onboarding:\n  stance:\
  \ unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, mass-extract, or resell our data, models or analysis outputs without our prior written consent\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.songbrain.ai/llms.txt\n  x-probed: https://songbrain.ai\n"
source_yaml_url: https://artifacts.apis.io/songbrain-ai/ai-preferences/songbrain-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from songbrain-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Music
- Video
---
