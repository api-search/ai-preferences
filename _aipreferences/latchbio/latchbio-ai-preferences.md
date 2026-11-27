---
api_specs:
- filename: latchbio-openapi-generated.yml
  format: yaml
  label: LatchBio API
  slug: latchbio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latchbio/openapi/_ae-authored/latchbio-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any automated software, devices or other processes to “scrape,” extract, or download data from the LatchBio Property (other than Customer Content) without the prior written consent of LatchBio;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Customer Content will be shared with Third-Party Services that provide the AI Tools in order to provide the LatchBio Platform.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://latch.bio
  train_ai:
    stance: prohibited
    text: 'No Model Training: Your data isn’t used to train machine learning models.'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: LatchBio
provenance_date: '2026-11-09'
provider_name: LatchBio
provider_slug: latchbio
slug: latchbio-ai-preferences
source_date: '2026-11-09'
source_filename: latchbio-ai-preferences.yml
source_heading: AI Preferences
source_page: https://wiki.latch.bio/resources/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LatchBio\naid: latchbio\nurl: https://wiki.latch.bio/resources/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 'No Model Training: Your data isn’t used to train machine learning models.'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Customer Content will be shared with Third-Party Services that provide the AI Tools in order to provide\n    the LatchBio Platform.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any automated software, devices or other processes to “scrape,” extract,\
  \ or download data from the LatchBio\n    Property (other than Customer Content) without the prior written consent of LatchBio;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://latch.bio\n"
source_yaml_url: https://artifacts.apis.io/latchbio/ai-preferences/latchbio-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from LatchBio's own page on 2026-11-09.
synthetic: false
tags:
- Biotechnology
- Lab Automation
- Data Analytics
- Machine Learning
- Platform
- Company
---
