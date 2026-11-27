---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: The Customer may connect any AI Client that authenticates using valid credentials issued in respect of the Account.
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
    x-probed: https://www.helical.bio
  train_ai:
    stance: conditional
    text: Helical shall not use Customer Data, Derived Artefacts or Outputs to train, evaluate or improve any Base Model, or any model made available to any other customer, except with the Customer's prior express consent given in writing in a separate agreement.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Helical
provenance_date: '2026-11-09'
provider_name: Helical
provider_slug: helical
slug: helical-ai-preferences
source_date: '2026-11-09'
source_filename: helical-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.helical.bio/plugin/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Helical\naid: helical\nurl: https://www.helical.bio/plugin/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Helical shall not use Customer Data, Derived Artefacts or Outputs to train, evaluate or improve any Base\n    Model, or any model made available to any other customer, except with the Customer's prior express consent given\n    in writing in a separate agreement.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: The Customer may connect\
  \ any AI Client that authenticates using valid credentials issued in respect of the\n    Account.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.helical.bio\n"
source_yaml_url: https://artifacts.apis.io/helical/ai-preferences/helical-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Helical's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Biotechnology
- Artificial Intelligence
- Drug Discovery
- Bioinformatics
- Platform
---
