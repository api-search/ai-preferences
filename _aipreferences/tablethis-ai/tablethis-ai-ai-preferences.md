---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: We may restrict, suspend, rate-limit, or revoke an integration when reasonably necessary for security, reliability, legal compliance, or protection of the Service or other users.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: 'Depending on the permissions you grant, a connected AI client or application may be able to: read Customer Content; search Customer Content;'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://tablethis.ai
  train_ai:
    stance: prohibited
    text: We do not use Customer Content to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: tablethis-ai
provenance_date: '2026-11-10'
provider_name: tablethis-ai
provider_slug: tablethis-ai
slug: tablethis-ai-ai-preferences
source_date: '2026-11-10'
source_filename: tablethis-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.tablethis.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: tablethis-ai\naid: tablethis-ai\nurl: https://www.tablethis.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Customer Content to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: 'Depending on the permissions you grant, a connected AI client or application may be able to: read Customer\n    Content; search Customer Content;'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: We may restrict, suspend, rate-limit, or revoke an integration when reasonably necessary for\
  \ security, reliability,\n    legal compliance, or protection of the Service or other users.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://tablethis.ai\n"
source_yaml_url: https://artifacts.apis.io/tablethis-ai/ai-preferences/tablethis-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from tablethis-ai's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Database
- Collaboration
- Internal Apps
- Low-Code
---
