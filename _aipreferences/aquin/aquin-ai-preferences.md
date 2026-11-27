---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Aquin Labs may suspend or terminate accounts that violate these Terms or our Acceptable Use Policy without prior notice.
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
    x-probed: https://aquin.app
  train_ai:
    stance: prohibited
    text: We do not use your models or session data to train Aquin Labs systems, for advertising, or for profiling.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Aquin
provenance_date: '2026-11-09'
provider_name: Aquin
provider_slug: aquin
slug: aquin-ai-preferences
source_date: '2026-11-09'
source_filename: aquin-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.aquin.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aquin\naid: aquin\nurl: https://www.aquin.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://www.aquin.app/acceptable-use-policy\n  - https://www.aquin.app/terms\ntrain_ai:\n  stance: prohibited\n  text: We do not use your models or session data to train Aquin Labs systems, for advertising, or for profiling.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Aquin Labs may suspend or terminate accounts that violate these Terms or our Acceptable Use Policy without\n\
  \    prior notice.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aquin.app\n"
source_yaml_url: https://artifacts.apis.io/aquin/ai-preferences/aquin-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Aquin's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Machine Learning
- Foundation Models
- Open Source
- Research
---
