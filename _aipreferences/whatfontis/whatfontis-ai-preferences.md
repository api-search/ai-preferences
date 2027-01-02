---
api_specs:
- filename: whatfontis-openapi-generated.yml
  format: yaml
  label: WhatFontIS API
  slug: whatfontis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatfontis/openapi/_ae-authored/whatfontis-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use robots, spiders, scrapers, crawlers or any other automated means to access, copy, download, extract or harvest the pages, images, font previews or any other content or resources of this website, in whole or in part
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: These restrictions also apply to content obtained through our API, which may only be used as set out in the terms of your API subscription.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://whatfontis.com
  train_ai:
    stance: prohibited
    text: use this website, its pages, images, font previews, rendered glyphs, outlines, sample texts, font names and descriptions, identification results, or any other content, data or visual elements included on or made available through it, in connection with the development, training, fine-tuning, testing or evaluation of artificial intelligence (AI) or machine learning models
  train_genai:
    stance: prohibited
    text: including, but not limited to, generative AI, large language models or deep learning systems
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: WhatFontIS
provenance_date: '2026-11-10'
provider_name: WhatFontIS
provider_slug: whatfontis
slug: whatfontis-ai-preferences
source_date: '2026-11-10'
source_filename: whatfontis-ai-preferences.yml
source_heading: AI Preferences
source_page: https://whatfontis.com/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: WhatFontIS\naid: whatfontis\nurl: https://whatfontis.com/terms.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use this website, its pages, images, font previews, rendered glyphs, outlines, sample texts, font names\n    and descriptions, identification results, or any other content, data or visual elements included on or made\n    available through it, in connection with the development, training, fine-tuning, testing or evaluation of artificial\n    intelligence (AI) or machine learning models\ntrain_genai:\n  stance: prohibited\n  text: including, but not limited to, generative\
  \ AI, large language models or deep learning systems\nai_use:\n  stance: conditional\n  text: These restrictions also apply to content obtained through our API, which may only be used as set out in\n    the terms of your API subscription.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use robots, spiders, scrapers, crawlers or any other automated means to access, copy, download, extract\n    or harvest the pages, images, font previews or any other content or resources of this website, in whole or in\n    part\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://whatfontis.com\n"
source_yaml_url: https://artifacts.apis.io/whatfontis/ai-preferences/whatfontis-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from WhatFontIS's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Font Identification
- Artificial Intelligence
- Design Tools
- Typography
---
