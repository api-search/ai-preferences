---
api_specs:
- filename: cybermaxtools-com-namewhere-api-openapi.yml
  format: yaml
  label: cybermaxtools-com Namewhere API
  slug: cybermaxtools-com-namewhere-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cybermaxtools-com/openapi/cybermaxtools-com-namewhere-api-openapi.yml
claim_count: 2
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
    text: you may upload the files to AI game makers and AI coding assistants to build, edit and publish your own games
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://cybermaxtools.com/llms.txt
    x-probed: https://cybermaxtools.com
  train_ai:
    stance: prohibited
    text: Training or fine-tuning AI models on the files, or putting them in a dataset, is not allowed.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: cybermaxtools-com
provenance_date: '2026-11-09'
provider_name: cybermaxtools-com
provider_slug: cybermaxtools-com
slug: cybermaxtools-com-ai-preferences
source_date: '2026-11-09'
source_filename: cybermaxtools-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cybermaxtools.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: cybermaxtools-com\naid: cybermaxtools-com\nurl: https://cybermaxtools.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Training or fine-tuning AI models on the files, or putting them in a dataset, is not allowed.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: you may upload the files to AI game makers and AI coding assistants to build, edit and publish your own\n    games\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cybermaxtools.com/llms.txt\n  x-probed: https://cybermaxtools.com\n"
source_yaml_url: https://artifacts.apis.io/cybermaxtools-com/ai-preferences/cybermaxtools-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from cybermaxtools-com's own page on 2026-11-09.
synthetic: false
tags:
- Games
- Artificial Intelligence
- Data API
- Creator Kits
- Marketplace
---
