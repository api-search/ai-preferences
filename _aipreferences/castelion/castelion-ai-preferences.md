---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using any automated means, including, without limitation, “robots,” “spiders,” and “offline readers,” to access the Site in a manner that sends more request messages to the servers running the Site than a human can reasonably produce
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
    llms_txt_url: null
    x-probed: https://www.castelion.com
  train_ai:
    stance: prohibited
    text: using any content available on or via the Site (including any caption information, keywords, or other metadata) for any machine learning and/or artificial intelligence training or development purposes
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Castelion
provenance_date: '2026-11-09'
provider_name: Castelion
provider_slug: castelion
slug: castelion-ai-preferences
source_date: '2026-11-09'
source_filename: castelion-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.castelion.com/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Castelion\naid: castelion\nurl: https://www.castelion.com/terms-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: using any content available on or via the Site (including any caption information, keywords, or other metadata)\n    for any machine learning and/or artificial intelligence training or development purposes\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using any automated means, including, without limitation, “robots,” “spiders,”\
  \ and “offline readers,” to\n    access the Site in a manner that sends more request messages to the servers running the Site than a human can\n    reasonably produce\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.castelion.com\n"
source_yaml_url: https://artifacts.apis.io/castelion/ai-preferences/castelion-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Castelion's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Defense
- Aerospace
- Hypersonics
- Manufacturing
- Weapons Systems
- National Security
---
