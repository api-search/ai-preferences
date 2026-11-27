---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Enabling AI processing through third-party AI providers for coaching insights and analysis
  signals:
    ai_txt_url: https://aurora-coach.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://aurora-coach.com/llms.txt
    x-probed: https://aurora-coach.com
  train_ai:
    stance: conditional
    text: Aurora Coach may only train its proprietary models on aggregated, anonymized data that cannot identify you
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Aurora Coach
provenance_date: '2026-11-09'
provider_name: Aurora Coach
provider_slug: aurora-coach-com
slug: aurora-coach-com-ai-preferences
source_date: '2026-11-09'
source_filename: aurora-coach-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aurora-coach.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aurora Coach\naid: aurora-coach-com\nurl: https://aurora-coach.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Aurora Coach may only train its proprietary models on aggregated, anonymized data that cannot identify you\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Enabling AI processing through third-party AI providers for coaching insights and analysis\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: https://aurora-coach.com/ai.txt\n  llms_txt_url: https://aurora-coach.com/llms.txt\n  x-probed: https://aurora-coach.com\n"
source_yaml_url: https://artifacts.apis.io/aurora-coach-com/ai-preferences/aurora-coach-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Aurora Coach's own page on 2026-11-09.
synthetic: false
tags:
- Software
- Artificial Intelligence
- Continuous Improvement
- Team Performance
- Coaching
---
