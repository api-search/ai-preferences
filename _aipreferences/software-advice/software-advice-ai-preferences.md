---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Without G2's prior written consent, you may not (a) use robots, crawlers, scrapers, headless browsers, data-mining tools, or other automated means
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
    llms_txt_url: https://www.softwareadvice.com/llms.txt
    x-probed: https://www.softwareadvice.com
  train_ai:
    stance: prohibited
    text: use anything from the Site to train, test, validate, fine-tune, evaluate, benchmark or improve a machine-learning model
  train_genai:
    stance: prohibited
    text: use anything from the Site to train, test, validate, fine-tune, evaluate, benchmark or improve a machine-learning model, generative AI system
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Software Advice
provenance_date: '2026-11-10'
provider_name: Software Advice
provider_slug: software-advice
slug: software-advice-ai-preferences
source_date: '2026-11-10'
source_filename: software-advice-ai-preferences.yml
source_heading: AI Preferences
source_page: https://legal.g2.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Software Advice\naid: software-advice\nurl: https://legal.g2.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use anything from the Site to train, test, validate, fine-tune, evaluate, benchmark or improve a machine-learning\n    model\ntrain_genai:\n  stance: prohibited\n  text: use anything from the Site to train, test, validate, fine-tune, evaluate, benchmark or improve a machine-learning\n    model, generative AI system\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Without\
  \ G2's prior written consent, you may not (a) use robots, crawlers, scrapers, headless browsers, data-mining\n    tools, or other automated means\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.softwareadvice.com/llms.txt\n  x-probed: https://www.softwareadvice.com\n"
source_yaml_url: https://artifacts.apis.io/software-advice/ai-preferences/software-advice-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Software Advice's own page on 2026-11-10.
synthetic: false
tags:
- B2B
- Software Recommendations
- Software Reviews
- Analytics
- Gartner
---
