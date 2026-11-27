---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: any page or portion of the Services (through use of manual or automated means)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: We may provide services and solutions that include the use of artificial intelligence, such as reviewing student submitted essays compared to a project rubric.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://noredink.com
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
name: NoRedInk
provenance_date: '2026-11-10'
provider_name: NoRedInk
provider_slug: noredink
slug: noredink-ai-preferences
source_date: '2026-11-10'
source_filename: noredink-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.noredink.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: NoRedInk\naid: noredink\nurl: https://www.noredink.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We may provide services and solutions that include the use of artificial intelligence, such as reviewing\n    student submitted essays compared to a project rubric.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: any page or portion of the Services (through use of manual or automated means)\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://noredink.com\n"
source_yaml_url: https://artifacts.apis.io/noredink/ai-preferences/noredink-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from NoRedInk's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Education
- EdTech
- English Language Arts
- Grammar
- Writing
- Literacy
- K-12
- OAuth
- SSO
- Rostering
- Identity
- Authentication
---
