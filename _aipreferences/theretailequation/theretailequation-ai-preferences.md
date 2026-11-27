---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use automated bots, crawlers, scripts, or other automated tools to systematically extract content from the Sites.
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
    x-probed: https://theretailequation.com
  train_ai:
    stance: prohibited
    text: You may not use, reproduce, or scrape any content from the Sites for the purpose of training, fine-tuning, or developing artificial intelligence, machine learning, or large language model systems, whether commercial or non-commercial.
  train_genai:
    stance: prohibited
    text: You may not use, reproduce, or scrape any content from the Sites for the purpose of training, fine-tuning, or developing artificial intelligence, machine learning, or large language model systems, whether commercial or non-commercial.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Theretailequation
provenance_date: '2026-11-10'
provider_name: Theretailequation
provider_slug: theretailequation
slug: theretailequation-ai-preferences
source_date: '2026-11-10'
source_filename: theretailequation-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.theretailequation.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Theretailequation\naid: theretailequation\nurl: https://www.theretailequation.com/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use, reproduce, or scrape any content from the Sites for the purpose of training, fine-tuning,\n    or developing artificial intelligence, machine learning, or large language model systems, whether commercial\n    or non-commercial.\ntrain_genai:\n  stance: prohibited\n  text: You may not use, reproduce, or scrape any content from the Sites for the purpose of training, fine-tuning,\n    or developing artificial intelligence,\
  \ machine learning, or large language model systems, whether commercial\n    or non-commercial.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use automated bots, crawlers, scripts, or other automated tools to systematically extract content\n    from the Sites.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://theretailequation.com\n"
source_yaml_url: https://artifacts.apis.io/theretailequation/ai-preferences/theretailequation-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Theretailequation's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Retail
- Returns
- Fraud Prevention
- Transaction Authorization
- Analytics
- Loss Prevention
---
