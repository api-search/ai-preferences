---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Accessing or using the Services through automated means, including robots, spiders, generative AI solutions not provided by us, or data mining tools, is strictly forbidden except as explicitly authorized by us in writing or through a separate agreement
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.docketalarm.com
  train_ai:
    stance: prohibited
    text: Using the Services or Content for training any AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Docket Alarm
provenance_date: '2026-11-09'
provider_name: Docket Alarm
provider_slug: docket-alarm
slug: docket-alarm-ai-preferences
source_date: '2026-11-09'
source_filename: docket-alarm-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.docketalarm.com/TermsOfService
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Docket Alarm\naid: docket-alarm\nurl: https://www.docketalarm.com/TermsOfService\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Using the Services or Content for training any AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Accessing or using the Services through automated means, including robots, spiders, generative AI solutions\n    not provided by us, or data mining tools, is strictly forbidden except as explicitly authorized by us\
  \ in writing\n    or through a separate agreement\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.docketalarm.com\n"
source_yaml_url: https://artifacts.apis.io/docket-alarm/ai-preferences/docket-alarm-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Docket Alarm's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Legal Tech
- Litigation
- Data
---
