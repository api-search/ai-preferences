---
api_specs:
- filename: harmonic-openapi-generated.yml
  format: yaml
  label: Harmonic API
  slug: harmonic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harmonic/openapi/_ae-authored/harmonic-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: f. use web scraping, data harvesting, or bulk export, or other automated or non-human means or tools, intended, in each case, to extract content from the Services in any manner that we consider (in our sole discretion) excessive or abusive;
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
    llms_txt_url: https://www.harmonic.fun/llms.txt
    x-probed: https://www.harmonic.fun
  train_ai:
    stance: prohibited
    text: e. access or use the Services or any AI Customer Output to develop or Train any competing or substantially similar product or service (including any artificial intelligence model or machine learning system);
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Harmonic
provenance_date: '2026-11-09'
provider_name: Harmonic
provider_slug: harmonic
slug: harmonic-ai-preferences
source_date: '2026-11-09'
source_filename: harmonic-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.harmonic.fun/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Harmonic\naid: harmonic\nurl: https://www.harmonic.fun/legal/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: e. access or use the Services or any AI Customer Output to develop or Train any competing or substantially\n    similar product or service (including any artificial intelligence model or machine learning system);\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: f. use web scraping, data harvesting, or bulk export, or other automated\
  \ or non-human means or tools, intended,\n    in each case, to extract content from the Services in any manner that we consider (in our sole discretion) excessive\n    or abusive;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.harmonic.fun/llms.txt\n  x-probed: https://www.harmonic.fun\n"
source_yaml_url: https://artifacts.apis.io/harmonic/ai-preferences/harmonic-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Harmonic's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Mathematics
- Formal Verification
- Theorem Proving
- Lean
- Machine Reasoning
- Developer Tools
---
