---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, site search/retrieval application or other manual or automatic device to retrieve, index, “scrape,” “data mine” or otherwise gather Service content
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: uses technology provided technology provided by multiple third party AI subprocessors (the “AI providers”), including but not limited to, OpenAI, LLC
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.reforge.com
  train_ai:
    stance: conditional
    text: Reforge will not use Customer Data (in each case, including any inputs or outputs) to train, re-train or fine-tune any model that Reforge makes available for use by other parties in Reforge Build.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Reforge
provenance_date: '2026-11-10'
provider_name: Reforge
provider_slug: reforge
slug: reforge-ai-preferences
source_date: '2026-11-10'
source_filename: reforge-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.reforge.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Reforge\naid: reforge\nurl: https://www.reforge.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Reforge will not use Customer Data (in each case, including any inputs or outputs) to train, re-train or\n    fine-tune any model that Reforge makes available for use by other parties in Reforge Build.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: uses technology provided technology provided by multiple third party AI subprocessors (the “AI providers”),\n    including but not limited to, OpenAI, LLC\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, site search/retrieval application or other manual or automatic device to retrieve,\n    index, “scrape,” “data mine” or otherwise gather Service content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.reforge.com\n"
source_yaml_url: https://artifacts.apis.io/reforge/ai-preferences/reforge-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Reforge's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Feature Flags
- Feature Management
- Dynamic Configuration
- Live Config
- Experimentation
- Developer Tools
- SDK
- Observability
---
