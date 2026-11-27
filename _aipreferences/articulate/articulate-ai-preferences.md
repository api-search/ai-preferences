---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (f) access the Services by means other than interfaces Articulate provides.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Customer may provide Input to AI Features and receive Output.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.articulate.com
  train_ai:
    stance: conditional
    text: may retain and use De-Identified Data and Derived Structural Data to operate, maintain, protect, analyze, develop, test, benchmark, tune, and improve the Services and the models, prompts, retrieval layers, classifiers, systems, and features that support them.
  train_genai:
    stance: prohibited
    text: Articulate will not, and does not permit others to use Customer Content to train, re-train, fine-tune, or otherwise adjust the weights or parameters of any generative AI models unless Customer expressly authorizes such use.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Articulate
provenance_date: '2026-11-09'
provider_name: Articulate
provider_slug: articulate
slug: articulate-ai-preferences
source_date: '2026-11-09'
source_filename: articulate-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.articulate.com/360-terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Articulate\naid: articulate\nurl: https://www.articulate.com/360-terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: may retain and use De-Identified Data and Derived Structural Data to operate, maintain, protect, analyze,\n    develop, test, benchmark, tune, and improve the Services and the models, prompts, retrieval layers, classifiers,\n    systems, and features that support them.\ntrain_genai:\n  stance: prohibited\n  text: Articulate will not, and does not permit others to use Customer Content to train, re-train, fine-tune, or\n    otherwise adjust the weights or parameters\
  \ of any generative AI models unless Customer expressly authorizes\n    such use.\nai_use:\n  stance: allowed\n  text: Customer may provide Input to AI Features and receive Output.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (f) access the Services by means other than interfaces Articulate provides.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.articulate.com\n"
source_yaml_url: https://artifacts.apis.io/articulate/ai-preferences/articulate-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Articulate's own page on 2026-11-09.
synthetic: false
tags:
- Company
- EdTech
- E-Learning
- LMS
- Training
- Course Authoring
- SSO
---
