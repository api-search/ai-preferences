---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: The Service may also include functional access points intended for use with independent automated agents and external tools. When using the connectivity features, you are responsible for the security of your local operating environment and the integrity of the external tools you employ.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: the AI Features are provided to you ‘as is’ with no warranties or representations of any kind
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://sparkmailapp.com
  train_ai:
    stance: prohibited
    text: you shall not use the AI Features to create, train, or improve (directly or indirectly) a similar foundation or large language learning model or other generative artificial intelligence service
  train_genai:
    stance: prohibited
    text: you shall not use the AI Features to create, train, or improve (directly or indirectly) a similar foundation or large language learning model or other generative artificial intelligence service
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Spark Mail (Readdle)
provenance_date: '2026-11-10'
provider_name: Spark Mail (Readdle)
provider_slug: readdle-spark
slug: readdle-spark-ai-preferences
source_date: '2026-11-10'
source_filename: readdle-spark-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sparkmailapp.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Spark Mail (Readdle)\naid: readdle-spark\nurl: https://sparkmailapp.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: you shall not use the AI Features to create, train, or improve (directly or indirectly) a similar foundation\n    or large language learning model or other generative artificial intelligence service\ntrain_genai:\n  stance: prohibited\n  text: you shall not use the AI Features to create, train, or improve (directly or indirectly) a similar foundation\n    or large language learning model or other generative artificial intelligence service\nai_use:\n  stance:\
  \ conditional\n  text: the AI Features are provided to you ‘as is’ with no warranties or representations of any kind\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: The Service may also include functional access points intended for use with independent automated agents\n    and external tools. When using the connectivity features, you are responsible for the security of your local\n    operating environment and the integrity of the external tools you employ.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://sparkmailapp.com\n"
source_yaml_url: https://artifacts.apis.io/readdle-spark/ai-preferences/readdle-spark-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Spark Mail (Readdle)'s own page on 2026-11-10.
synthetic: false
tags:
- Email
- Productivity
- iOS
- macOS
- Android
---
