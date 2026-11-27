---
api_specs:
- filename: gapup-io-openapi-generated.yml
  format: yaml
  label: gapup-io API
  slug: gapup-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gapup-io/openapi/_ae-authored/gapup-io-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: de scraper, d'extraire massivement ou d'automatiser la récupération des contenus, démos publiques ou outputs des expertises sans autorisation écrite préalable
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
    llms_txt_url: https://www.gapup.io/llms.txt
    x-probed: https://www.gapup.io
  train_ai:
    stance: prohibited
    text: Aucune donnée client n'est utilisée pour entraîner des modèles d'IA
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: gapup-io
provenance_date: '2026-11-09'
provider_name: gapup-io
provider_slug: gapup-io
slug: gapup-io-ai-preferences
source_date: '2026-11-09'
source_filename: gapup-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.gapup.io/legal/cgu
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: gapup-io\naid: gapup-io\nurl: https://www.gapup.io/legal/cgu\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Aucune donnée client n'est utilisée pour entraîner des modèles d'IA\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: de scraper, d'extraire massivement ou d'automatiser la récupération des contenus, démos publiques ou outputs\n    des expertises sans autorisation écrite préalable\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.gapup.io/llms.txt\n  x-probed: https://www.gapup.io\n"
source_yaml_url: https://artifacts.apis.io/gapup-io/ai-preferences/gapup-io-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from gapup-io's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Finance
- Compliance
- Enterprise
---
