---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Accounts created by bots or other unauthorised automated means are not permitted.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Diggle includes features that use artificial intelligence — including AI models operated by our sub-processors
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://diggle.com
  train_ai:
    stance: prohibited
    text: We don't use your content, your Diggle's data, or Participants' answers to train or improve any AI model, and we don't permit our AI sub-processors or any other third party to do so either.
  train_genai:
    stance: prohibited
    text: We don't use your content, your Diggle's data, or Participants' answers to train or improve any AI model, and we don't permit our AI sub-processors or any other third party to do so either.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Diggle
provenance_date: '2026-11-09'
provider_name: Diggle
provider_slug: diggle
slug: diggle-ai-preferences
source_date: '2026-11-09'
source_filename: diggle-ai-preferences.yml
source_heading: AI Preferences
source_page: https://diggle.com/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Diggle\naid: diggle\nurl: https://diggle.com/terms-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We don't use your content, your Diggle's data, or Participants' answers to train or improve any AI model,\n    and we don't permit our AI sub-processors or any other third party to do so either.\ntrain_genai:\n  stance: prohibited\n  text: We don't use your content, your Diggle's data, or Participants' answers to train or improve any AI model,\n    and we don't permit our AI sub-processors or any other third party to do so either.\nai_use:\n  stance: allowed\n  text: Diggle includes\
  \ features that use artificial intelligence — including AI models operated by our sub-processors\nagent_onboarding:\n  stance: prohibited\n  text: Accounts created by bots or other unauthorised automated means are not permitted.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://diggle.com\n"
source_yaml_url: https://artifacts.apis.io/diggle/ai-preferences/diggle-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_onboarding
summary_line: 4 quoted statements, read from Diggle's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Education
- Collaboration
- Surveys
- Software-as-a-Service
---
