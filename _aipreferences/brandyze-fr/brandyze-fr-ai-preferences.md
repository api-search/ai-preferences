---
api_specs:
- filename: brandyze-fr-openapi-generated.yml
  format: yaml
  label: Brandyze API
  slug: brandyze-fr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandyze-fr/openapi/_ae-authored/brandyze-fr-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: en cas d'usage frauduleux du service (scraping abusif, contournement des quotas, tentative d'intrusion, etc.)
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
    llms_txt_url: https://brandyze.fr/llms.txt
    x-probed: https://brandyze.fr
  train_ai:
    stance: conditional
    text: Le Vendeur conserve le droit d'utiliser ces contenus de manière anonymisée pour améliorer ses modèles, sauf opposition expresse du Client.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Brandyze
provenance_date: '2026-11-09'
provider_name: Brandyze
provider_slug: brandyze-fr
slug: brandyze-fr-ai-preferences
source_date: '2026-11-09'
source_filename: brandyze-fr-ai-preferences.yml
source_heading: AI Preferences
source_page: https://brandyze.fr/cgv
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Brandyze\naid: brandyze-fr\nurl: https://brandyze.fr/cgv\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Le Vendeur conserve le droit d'utiliser ces contenus de manière anonymisée pour améliorer ses modèles, sauf\n    opposition expresse du Client.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: en cas d'usage frauduleux du service (scraping abusif, contournement des quotas, tentative d'intrusion,\n    etc.)\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://brandyze.fr/llms.txt\n  x-probed: https://brandyze.fr\n"
source_yaml_url: https://artifacts.apis.io/brandyze-fr/ai-preferences/brandyze-fr-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Brandyze's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Marketing
- Content Generation
- Brand Analysis
- Creator Tools
---
