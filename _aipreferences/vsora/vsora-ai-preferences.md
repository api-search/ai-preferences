---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Any other systematic extraction of content using robots, scrapers or other automated tools requires VSORA’s prior written consent.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Indexing and referencing of the Website by search engines and by AI-based search and assistant tools, including the display of short extracts with a link to the Website, are permitted.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://vsora.com
  train_ai:
    stance: prohibited
    text: VSORA reserves its rights over the content of the Website with respect to text and data mining for the development and training of artificial intelligence models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: VSORA
provenance_date: '2026-11-10'
provider_name: VSORA
provider_slug: vsora
slug: vsora-ai-preferences
source_date: '2026-11-10'
source_filename: vsora-ai-preferences.yml
source_heading: AI Preferences
source_page: https://vsora.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: VSORA\naid: vsora\nurl: https://vsora.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: VSORA reserves its rights over the content of the Website with respect to text and data mining for the development\n    and training of artificial intelligence models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Indexing and referencing of the Website by search engines and by AI-based search and assistant tools, including\n    the display of short extracts with a link to the Website, are permitted.\nagent_onboarding:\n  stance: unstated\n  text:\
  \ null\nagent_actions:\n  stance: conditional\n  text: Any other systematic extraction of content using robots, scrapers or other automated tools requires VSORA’s\n    prior written consent.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://vsora.com\n"
source_yaml_url: https://artifacts.apis.io/vsora/ai-preferences/vsora-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from VSORA's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Semiconductors
- Inference
- Edge AI
- Hardware
- Data Center
---
