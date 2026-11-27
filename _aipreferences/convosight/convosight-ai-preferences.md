---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Credentials, tokens and API keys may be used only by Customer and the Authorised Users for whom they are issued.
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
    llms_txt_url: https://www.convosight.com/llms.txt
    x-probed: https://www.convosight.com
  train_ai:
    stance: conditional
    text: ConvoSight will not use Customer Data and source content to train or fine-tune a general-purpose model unless the applicable customer agreement and source rights expressly permit it.
  train_genai:
    stance: conditional
    text: ConvoSight does not authorise providers acting on its behalf to use Customer Data, Customer-specific Outputs, personal information contained in them, or public content supplied by ConvoSight to train or fine-tune general-purpose models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Convosight
provenance_date: '2026-11-09'
provider_name: Convosight
provider_slug: convosight
slug: convosight-ai-preferences
source_date: '2026-11-09'
source_filename: convosight-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.convosight.com/policies/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Convosight\naid: convosight\nurl: https://www.convosight.com/policies/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: ConvoSight will not use Customer Data and source content to train or fine-tune a general-purpose model unless\n    the applicable customer agreement and source rights expressly permit it.\ntrain_genai:\n  stance: conditional\n  text: ConvoSight does not authorise providers acting on its behalf to use Customer Data, Customer-specific Outputs,\n    personal information contained in them, or public content supplied by ConvoSight to train or fine-tune general-purpose\n\
  \    models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Credentials, tokens and API keys may be used only by Customer and the Authorised Users for whom they are\n    issued.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.convosight.com/llms.txt\n  x-probed: https://www.convosight.com\n"
source_yaml_url: https://artifacts.apis.io/convosight/ai-preferences/convosight-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Convosight's own page on 2026-11-09.
synthetic: false
tags:
- Social Intelligence
- Video Analytics
- Consumer Insights
- Market Research
- Brand Analytics
- Multilingual Intelligence
---
