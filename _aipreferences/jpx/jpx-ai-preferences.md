---
api_specs:
- filename: jpx-openapi-generated.yml
  format: yaml
  label: Japan Exchange Group API
  slug: jpx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jpx/openapi/_ae-authored/jpx-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Please refrain from automatic information retrieval and other operations which may lead to high-load and/or high frequency access.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: When generative AI or similar technologies are used to learn, analyze, or create content based on information from this website, any actions that infringe copyrights or any other rights or interests, are inappropriate or contrary to the purpose or operational policy of this website, or could harm or disadvantage JPX are strictly prohibited.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.jpx.co.jp
  train_ai:
    stance: conditional
    text: When generative AI or similar technologies are used to learn, analyze, or create content based on information from this website, any actions that infringe copyrights or any other rights or interests, are inappropriate or contrary to the purpose or operational policy of this website, or could harm or disadvantage JPX are strictly prohibited.
  train_genai:
    stance: conditional
    text: When generative AI or similar technologies are used to learn, analyze, or create content based on information from this website, any actions that infringe copyrights or any other rights or interests, are inappropriate or contrary to the purpose or operational policy of this website, or could harm or disadvantage JPX are strictly prohibited.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: JPX (Japan Exchange Group)
provenance_date: '2026-11-09'
provider_name: Japan Exchange Group
provider_slug: jpx
slug: jpx-ai-preferences
source_date: '2026-11-09'
source_filename: jpx-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.jpx.co.jp/english/term-of-use/index.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: JPX (Japan Exchange Group)\naid: jpx\nurl: https://www.jpx.co.jp/english/term-of-use/index.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: When generative AI or similar technologies are used to learn, analyze, or create content based on information\n    from this website, any actions that infringe copyrights or any other rights or interests, are inappropriate\n    or contrary to the purpose or operational policy of this website, or could harm or disadvantage JPX are strictly\n    prohibited.\ntrain_genai:\n  stance: conditional\n  text: When generative AI or similar technologies\
  \ are used to learn, analyze, or create content based on information\n    from this website, any actions that infringe copyrights or any other rights or interests, are inappropriate\n    or contrary to the purpose or operational policy of this website, or could harm or disadvantage JPX are strictly\n    prohibited.\nai_use:\n  stance: conditional\n  text: When generative AI or similar technologies are used to learn, analyze, or create content based on information\n    from this website, any actions that infringe copyrights or any other rights or interests, are inappropriate\n    or contrary to the purpose or operational policy of this website, or could harm or disadvantage JPX are strictly\n    prohibited.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Please refrain from automatic information retrieval and other operations which may lead to high-load and/or\n    high frequency access.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.jpx.co.jp\n"
source_yaml_url: https://artifacts.apis.io/jpx/ai-preferences/jpx-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from JPX (Japan Exchange Group)'s own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Market Data
- Stocks
- Exchange
- Trading
- Derivatives
- Indices
- Reference Data
- Japan
---
