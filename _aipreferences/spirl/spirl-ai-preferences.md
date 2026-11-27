---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: “crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Website or Content (through use of manual or automated means)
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
    llms_txt_url: https://www.defakto.security/llms.txt
    x-probed: https://www.defakto.security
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
name: Spirl
provenance_date: '2026-11-10'
provider_name: Spirl
provider_slug: spirl
slug: spirl-ai-preferences
source_date: '2026-11-10'
source_filename: spirl-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.defakto.security/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Spirl\naid: spirl\nurl: https://www.defakto.security/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: “crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Website or Content (through\n    use of manual or automated means)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://www.defakto.security/llms.txt\n  x-probed: https://www.defakto.security\n"
source_yaml_url: https://artifacts.apis.io/spirl/ai-preferences/spirl-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Spirl's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- Identity
- Non-Human Identity
- Workload Identity
- SPIFFE
- Secrets Management
- Zero Trust
- CI/CD Security
- Kubernetes
- AI Agents
---
