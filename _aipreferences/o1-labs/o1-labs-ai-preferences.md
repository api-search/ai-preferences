---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use software, automated agents, or scripts to produce multiple accounts on the Site or to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Site
  agent_onboarding:
    stance: prohibited
    text: use software, automated agents, or scripts to produce multiple accounts on the Site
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
    llms_txt_url: null
    x-probed: https://o1labs.org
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
name: o1 Labs
provenance_date: '2026-11-10'
provider_name: o1 Labs
provider_slug: o1-labs
slug: o1-labs-ai-preferences
source_date: '2026-11-10'
source_filename: o1-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.o1labs.org/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: o1 Labs\naid: o1-labs\nurl: https://www.o1labs.org/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use software, automated agents, or scripts to produce multiple accounts on the Site\nagent_actions:\n  stance: prohibited\n  text: use software, automated agents, or scripts to produce multiple accounts on the Site or to generate automated\n    searches, requests, or queries to (or to strip, scrape, or mine data from) the Site\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://o1labs.org\n"
source_yaml_url: https://artifacts.apis.io/o1-labs/ai-preferences/o1-labs-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from o1 Labs's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Crypto Infrastructure
- Blockchain
- Zero Knowledge
- Cryptography
- ZK Apps
- Developer Tools
- SDK
---
