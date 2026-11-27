---
api_specs:
- filename: napkin-visuals-api-openapi.yml
  format: yaml
  label: Napkin Visuals API
  slug: napkin-visuals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/napkin/openapi/napkin-visuals-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you shall not use any manual or automated software, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to "scrape" or download data from any web pages contained in the Site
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
    llms_txt_url: https://www.napkin.ai/llms.txt
    x-probed: https://www.napkin.ai
  train_ai:
    stance: conditional
    text: Napkin does not use the content of your visuals for AI model training purposes. However, Napkin may collect and use data pertaining to your interactions with our AI features to improve our models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Napkin
provenance_date: '2026-11-10'
provider_name: Napkin
provider_slug: napkin
slug: napkin-ai-preferences
source_date: '2026-11-10'
source_filename: napkin-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.napkin.ai/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Napkin\naid: napkin\nurl: https://www.napkin.ai/terms-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Napkin does not use the content of your visuals for AI model training purposes. However, Napkin may collect\n    and use data pertaining to your interactions with our AI features to improve our models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you shall not use any manual or automated software, devices or other\
  \ processes (including but not limited\n    to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to \"scrape\" or download data\n    from any web pages contained in the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.napkin.ai/llms.txt\n  x-probed: https://www.napkin.ai\n"
source_yaml_url: https://artifacts.apis.io/napkin/ai-preferences/napkin-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Napkin's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Visualization
- Diagramming
- Infographics
- Presentations
- Content Generation
- Developer API
- Design
---
