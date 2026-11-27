---
claim_count: 5
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use web scraping, web harvesting, or other data extraction methods, or test or audit any portion of the Services without Vallor’s prior written authorization
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Services
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Processing User Content through AI Components to provide the Services is permitted and does not constitute model training.
  signals:
    ai_txt_url: https://www.vallor.ai/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.vallor.ai/llms.txt
    x-probed: https://www.vallor.ai
  train_ai:
    stance: prohibited
    text: Vallor will not use User Content, System Data, or data derived from either to train or fine-tune any artificial intelligence or machine learning model, including Vallor’s or a third party’s models
  train_genai:
    stance: prohibited
    text: Vallor will not use User Content, System Data, or data derived from either to train or fine-tune any artificial intelligence or machine learning model, including Vallor’s or a third party’s models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Vallor
provenance_date: '2026-11-10'
provider_name: Vallor
provider_slug: vallor
slug: vallor-ai-preferences
source_date: '2026-11-10'
source_filename: vallor-ai-preferences.yml
source_heading: AI Preferences
source_page: https://vallor.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vallor\naid: vallor\nurl: https://vallor.ai/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Vallor will not use User Content, System Data, or data derived from either to train or fine-tune any artificial\n    intelligence or machine learning model, including Vallor’s or a third party’s models\ntrain_genai:\n  stance: prohibited\n  text: Vallor will not use User Content, System Data, or data derived from either to train or fine-tune any artificial\n    intelligence or machine learning model, including Vallor’s or a third party’s models\nai_use:\n  stance: allowed\n  text: Processing\
  \ User Content through AI Components to provide the Services is permitted and does not constitute\n    model training.\nagent_onboarding:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Services\nagent_actions:\n  stance: prohibited\n  text: use web scraping, web harvesting, or other data extraction methods, or test or audit any portion of the\n    Services without Vallor’s prior written authorization\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://www.vallor.ai/ai.txt\n  llms_txt_url: https://www.vallor.ai/llms.txt\n  x-probed: https://www.vallor.ai\n"
source_yaml_url: https://artifacts.apis.io/vallor/ai-preferences/vallor-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 5 quoted statements, read from Vallor's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Contract Management
- Contract Lifecycle Management
- Procurement
- Legal
- Sales
- Artificial Intelligence
- AI Agents
---
