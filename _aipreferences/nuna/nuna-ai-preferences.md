---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access or search the Services or download content from the Services using any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other than the software and search agents provided by Nuna or other generally available third-party web browsers;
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
    x-probed: https://www.nuna.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: conditional
    text: The foregoing license includes the right to use User Content with training algorithms, machine learning, and artificial intelligence (conversational and generative tools) used in connection with the Services.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Nuna
provenance_date: '2026-11-10'
provider_name: Nuna
provider_slug: nuna
slug: nuna-ai-preferences
source_date: '2026-11-10'
source_filename: nuna-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nuna.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nuna\naid: nuna\nurl: https://www.nuna.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: conditional\n  text: The foregoing license includes the right to use User Content with training algorithms, machine learning,\n    and artificial intelligence (conversational and generative tools) used in connection with the Services.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access or search the Services or download content from the Services\
  \ using any engine, software,\n    tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other\n    than the software and search agents provided by Nuna or other generally available third-party web browsers;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.nuna.com\n"
source_yaml_url: https://artifacts.apis.io/nuna/ai-preferences/nuna-ai-preferences.yml
stated_fields:
- train_genai
- agent_actions
summary_line: 2 quoted statements, read from Nuna's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Health Data
- Medicaid
- Medicare
- Analytics
- Chronic Care
- Digital Health
- Artificial Intelligence
- Mobile
---
