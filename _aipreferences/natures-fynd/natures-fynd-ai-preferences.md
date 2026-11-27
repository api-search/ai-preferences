---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use bots, scrapers, crawlers, or other automated tools to access, extract, copy, or monitor website content.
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
    x-probed: https://www.naturesfynd.com
  train_ai:
    stance: prohibited
    text: Use website content to train, develop, improve, or validate artificial intelligence, machine learning, or similar models without our prior written consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Nature's Fynd
provenance_date: '2026-11-10'
provider_name: Nature's Fynd
provider_slug: natures-fynd
slug: natures-fynd-ai-preferences
source_date: '2026-11-10'
source_filename: natures-fynd-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.thefyndergroup.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nature's Fynd\naid: natures-fynd\nurl: https://www.thefyndergroup.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use website content to train, develop, improve, or validate artificial intelligence, machine learning, or\n    similar models without our prior written consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use bots, scrapers, crawlers, or other automated tools to access, extract, copy, or monitor website content.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.naturesfynd.com\n"
source_yaml_url: https://artifacts.apis.io/natures-fynd/ai-preferences/natures-fynd-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Nature's Fynd's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Food
- Biotechnology
- Fermentation
- Alternative Protein
- Manufacturing
---
