---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Certain Services utilize generative AI to analyze Files and Output, such as summarization, inconsistency detection, and intelligent querying (“AI Analysis Features”).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://verbit.ai/llms.txt
    x-probed: https://verbit.ai
  train_ai:
    stance: conditional
    text: Supplier may use data derived from Files and Output to train its general-purpose automatic speech recognition engine (“General ASR Training”).
  train_genai:
    stance: prohibited
    text: Supplier shall not use (and shall not allow any of its providers to use) Customer’s Files, Output, or data derived therefrom, whether identifiable or de-identified, to train, fine-tune, or incorporate into the weights of any generative AI model or large language model whose output is exposed to any third party, other than for the purpose of providing the Services to Customer.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: VerbIT
provenance_date: '2026-11-10'
provider_name: VerbIT
provider_slug: verbit
slug: verbit-ai-preferences
source_date: '2026-11-10'
source_filename: verbit-ai-preferences.yml
source_heading: AI Preferences
source_page: https://verbit.ai/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: VerbIT\naid: verbit\nurl: https://verbit.ai/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Supplier may use data derived from Files and Output to train its general-purpose automatic speech recognition\n    engine (“General ASR Training”).\ntrain_genai:\n  stance: prohibited\n  text: Supplier shall not use (and shall not allow any of its providers to use) Customer’s Files, Output, or data\n    derived therefrom, whether identifiable or de-identified, to train, fine-tune, or incorporate into the weights\n    of any generative AI model or large language model whose\
  \ output is exposed to any third party, other than for\n    the purpose of providing the Services to Customer.\nai_use:\n  stance: allowed\n  text: Certain Services utilize generative AI to analyze Files and Output, such as summarization, inconsistency\n    detection, and intelligent querying (“AI Analysis Features”).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://verbit.ai/llms.txt\n  x-probed: https://verbit.ai\n"
source_yaml_url: https://artifacts.apis.io/verbit/ai-preferences/verbit-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from VerbIT's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Ai Enterprise Software
- Transcription
- Captioning
- Speech Recognition
- Accessibility
- Artificial Intelligence
- Media
---
