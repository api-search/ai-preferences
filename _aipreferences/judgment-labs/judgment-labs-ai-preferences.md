---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (i) develop any scripts or software applications that interact with or integrate with the Services unless first authorized in writing by Judgment Labs;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Customer may elect to enable features of the Services that use artificial intelligence models or other similar technologies ("AI Tools") to generate results or other content ("Output") based on Customer-provided prompts or data ("Input").
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.judgmentlabs.ai
  train_ai:
    stance: prohibited
    text: Judgment Labs will not use Input or Output to train or improve Judgment Labs's or any third party's models, except as required to provide the Services.
  train_genai:
    stance: prohibited
    text: Judgment Labs will not use Customer Data for product development or model training
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Judgment Labs
provenance_date: '2026-11-09'
provider_name: Judgment Labs
provider_slug: judgment-labs
slug: judgment-labs-ai-preferences
source_date: '2026-11-09'
source_filename: judgment-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://app.judgmentlabs.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Judgment Labs\naid: judgment-labs\nurl: https://app.judgmentlabs.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Judgment Labs will not use Input or Output to train or improve Judgment Labs's or any third party's models,\n    except as required to provide the Services.\ntrain_genai:\n  stance: prohibited\n  text: Judgment Labs will not use Customer Data for product development or model training\nai_use:\n  stance: conditional\n  text: Customer may elect to enable features of the Services that use artificial intelligence models or other similar\n    technologies (\"AI Tools\")\
  \ to generate results or other content (\"Output\") based on Customer-provided prompts\n    or data (\"Input\").\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (i) develop any scripts or software applications that interact with or integrate with the Services unless\n    first authorized in writing by Judgment Labs;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.judgmentlabs.ai\n"
source_yaml_url: https://artifacts.apis.io/judgment-labs/ai-preferences/judgment-labs-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Judgment Labs's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Agents
- Artificial Intelligence
- Agent Evaluation
- Observability
- Tracing
- Monitoring
- LLM
- Developer Tools
- MCP
---
