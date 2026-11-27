---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Your use of connected apps remains subject to these Terms, including Acceptable Use; do not use a connection to scrape or bulk-extract the Service or to get around usage limits.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Service includes AI-assisted research, writing, drafting, summarization, planning, and analysis features.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.acatrove.com/llms.txt
    x-probed: https://acatrove.com
  train_ai:
    stance: conditional
    text: The operational license above does not authorize us to sell your User Content or use it to train general-purpose AI models unless you separately and affirmatively agree or a written customer agreement says otherwise.
  train_genai:
    stance: conditional
    text: The operational license above does not authorize us to sell your User Content or use it to train general-purpose AI models unless you separately and affirmatively agree or a written customer agreement says otherwise.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AcaTrove
provenance_date: '2026-11-09'
provider_name: AcaTrove
provider_slug: acatrove-com
slug: acatrove-com-ai-preferences
source_date: '2026-11-09'
source_filename: acatrove-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.acatrove.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AcaTrove\naid: acatrove-com\nurl: https://www.acatrove.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: The operational license above does not authorize us to sell your User Content or use it to train general-purpose\n    AI models unless you separately and affirmatively agree or a written customer agreement says otherwise.\ntrain_genai:\n  stance: conditional\n  text: The operational license above does not authorize us to sell your User Content or use it to train general-purpose\n    AI models unless you separately and affirmatively agree or a written customer agreement says\
  \ otherwise.\nai_use:\n  stance: allowed\n  text: The Service includes AI-assisted research, writing, drafting, summarization, planning, and analysis features.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Your use of connected apps remains subject to these Terms, including Acceptable Use; do not use a connection\n    to scrape or bulk-extract the Service or to get around usage limits.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.acatrove.com/llms.txt\n  x-probed: https://acatrove.com\n"
source_yaml_url: https://artifacts.apis.io/acatrove-com/ai-preferences/acatrove-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from AcaTrove's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Research
- Citations
- Knowledge Management
- Productivity
---
