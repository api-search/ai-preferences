---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access or search the Services or download content from the Services using any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: disclose and share such User Content with Blockit's third-party artificial intelligence and machine learning service providers in connection with operating, providing, and improving the Services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.blockit.com/llms.txt
    x-probed: https://www.blockit.com
  train_ai:
    stance: allowed
    text: (iii) fine-tune Blockit's machine learning models. For clarity, Blockit does not authorize the foregoing third parties to use your User Content to train their own models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Blockit AI
provenance_date: '2026-11-09'
provider_name: Blockit AI
provider_slug: blockit-ai
slug: blockit-ai-ai-preferences
source_date: '2026-11-09'
source_filename: blockit-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.blockit.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Blockit AI\naid: blockit-ai\nurl: https://www.blockit.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: (iii) fine-tune Blockit's machine learning models. For clarity, Blockit does not authorize the foregoing\n    third parties to use your User Content to train their own models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: disclose and share such User Content with Blockit's third-party artificial intelligence and machine learning\n    service providers in connection with operating, providing, and improving the Services\nagent_onboarding:\n \
  \ stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access or search the Services or download content from the Services using any engine, software,\n    tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.blockit.com/llms.txt\n  x-probed: https://www.blockit.com\n"
source_yaml_url: https://artifacts.apis.io/blockit-ai/ai-preferences/blockit-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Blockit AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Scheduling
- Productivity
- Calendar
---
