---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: systematically retrieve data or other content from the Site to a compile database or directory without written permission from us
  agent_onboarding:
    stance: prohibited
    text: access, search or create accounts for the Unikraft Services by any means other than Unikraft’s publicly supported interfaces (for example, “scraping” or creating accounts in bulk)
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
    llms_txt_url: https://unikraft.com/llms.txt
    x-probed: https://unikraft.com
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
name: Unikraft
provenance_date: '2026-11-10'
provider_name: Unikraft
provider_slug: unikraft
slug: unikraft-ai-preferences
source_date: '2026-11-10'
source_filename: unikraft-ai-preferences.yml
source_heading: AI Preferences
source_page: https://unikraft.com/company/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Unikraft\naid: unikraft\nurl: https://unikraft.com/company/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: access, search or create accounts for the Unikraft Services by any means other than Unikraft’s publicly\n    supported interfaces (for example, “scraping” or creating accounts in bulk)\nagent_actions:\n  stance: conditional\n  text: systematically retrieve data or other content from the Site to a compile database or directory without\
  \ written\n    permission from us\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://unikraft.com/llms.txt\n  x-probed: https://unikraft.com\n"
source_yaml_url: https://artifacts.apis.io/unikraft/ai-preferences/unikraft-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Unikraft's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Unikernel
- Open Source
- Cloud-Native
- Performance
---
