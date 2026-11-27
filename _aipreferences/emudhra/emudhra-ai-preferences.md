---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Using any robot, spider, site search/retrieval application, or other device to retrieve or index any portion or the eMudhra services.
  agent_onboarding:
    stance: prohibited
    text: Creating user accounts by automated means or under false or fraudulent pretences.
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
    llms_txt_url: https://emudhra.com/llms.txt
    x-probed: https://emudhra.com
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
name: eMudhra
provenance_date: '2026-11-09'
provider_name: eMudhra
provider_slug: emudhra
slug: emudhra-ai-preferences
source_date: '2026-11-09'
source_filename: emudhra-ai-preferences.yml
source_heading: AI Preferences
source_page: https://emudhra.com/en-us/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: eMudhra\naid: emudhra\nurl: https://emudhra.com/en-us/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Creating user accounts by automated means or under false or fraudulent pretences.\nagent_actions:\n  stance: prohibited\n  text: Using any robot, spider, site search/retrieval application, or other device to retrieve or index any portion\n    or the eMudhra services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n \
  \ aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://emudhra.com/llms.txt\n  x-probed: https://emudhra.com\n"
source_yaml_url: https://artifacts.apis.io/emudhra/ai-preferences/emudhra-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from eMudhra's own page on 2026-11-09.
synthetic: false
tags:
- Company
- PKI
- Digital Trust
- Enterprise Software
- Security
---
