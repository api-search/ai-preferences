---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (iii) harvest, “scrape”, or use any other automatic device, program, algorithm or methodology, or any comparable manual process, to access, acquire, copy, or monitor any portion of the Service or Content;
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://a24films.com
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
name: A24
provenance_date: '2026-11-09'
provider_name: A24
provider_slug: a24
slug: a24-ai-preferences
source_date: '2026-11-09'
source_filename: a24-ai-preferences.yml
source_heading: AI Preferences
source_page: https://a24films.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: A24\naid: a24\nurl: https://a24films.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (iii) harvest, “scrape”, or use any other automatic device, program, algorithm or methodology, or any comparable\n    manual process, to access, acquire, copy, or monitor any portion of the Service or Content;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://a24films.com\n"
source_yaml_url: https://artifacts.apis.io/a24/ai-preferences/a24-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from A24's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Media
- Film
- Television
- Entertainment
- Streaming
- Merchandise
---
