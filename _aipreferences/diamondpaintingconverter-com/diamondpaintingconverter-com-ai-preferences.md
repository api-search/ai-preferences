---
api_specs:
- filename: diamondpaintingconverter-com-openapi-generated.yml
  format: yaml
  label: Diamond Painting Converter API
  slug: diamondpaintingconverter-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diamondpaintingconverter-com/openapi/_ae-authored/diamondpaintingconverter-com-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: The connection reads only patterns linked to your own account.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: Ordering, paying and subscription changes stay on this website; the assistant cannot do them.
  ai_use:
    stance: conditional
    text: After you give permission, the assistant can list the patterns linked to your account, show a pattern's fixed settings, and make the print-ready PDF after you confirm the dimensions.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://diamondpaintingconverter.com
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
name: Diamond Painting Converter
provenance_date: '2026-11-09'
provider_name: Diamond Painting Converter
provider_slug: diamondpaintingconverter-com
slug: diamondpaintingconverter-com-ai-preferences
source_date: '2026-11-09'
source_filename: diamondpaintingconverter-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://diamondpaintingconverter.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Diamond Painting Converter\naid: diamondpaintingconverter-com\nurl: https://diamondpaintingconverter.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: After you give permission, the assistant can list the patterns linked to your account, show a pattern's\n    fixed settings, and make the print-ready PDF after you confirm the dimensions.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: The connection reads only patterns linked to your own\
  \ account.\nagent_purchases:\n  stance: prohibited\n  text: Ordering, paying and subscription changes stay on this website; the assistant cannot do them.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://diamondpaintingconverter.com\n"
source_yaml_url: https://artifacts.apis.io/diamondpaintingconverter-com/ai-preferences/diamondpaintingconverter-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Diamond Painting Converter's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Diamond Painting
- Image Processing
- E-Commerce
- Previews
- Webshop Integrations
- Arts and Crafts
---
