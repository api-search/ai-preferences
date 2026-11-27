---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Customer will not (and will not permit anyone else to, including via automated means or AI agents), directly or indirectly, do any of the following
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services may use third-party artificial intelligence platforms (“AI Platforms”).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.wisdom.ai/llms.txt
    x-probed: https://www.wisdom.ai
  train_ai:
    stance: prohibited
    text: Wisdom shall not, and shall not allow third parties to, train or fine-tune any large language model or other artificial intelligence technology on Customer Data.
  train_genai:
    stance: prohibited
    text: Wisdom shall not, and shall not allow third parties to, train or fine-tune any large language model or other artificial intelligence technology on Customer Data.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Wisdom AI
provenance_date: '2026-11-10'
provider_name: Wisdom AI
provider_slug: wisdom-ai
slug: wisdom-ai-ai-preferences
source_date: '2026-11-10'
source_filename: wisdom-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.wisdom.ai/msa
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wisdom AI\naid: wisdom-ai\nurl: https://www.wisdom.ai/msa\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Wisdom shall not, and shall not allow third parties to, train or fine-tune any large language model or other\n    artificial intelligence technology on Customer Data.\ntrain_genai:\n  stance: prohibited\n  text: Wisdom shall not, and shall not allow third parties to, train or fine-tune any large language model or other\n    artificial intelligence technology on Customer Data.\nai_use:\n  stance: allowed\n  text: The Services may use third-party artificial intelligence platforms (“AI\
  \ Platforms”).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Customer will not (and will not permit anyone else to, including via automated means or AI agents), directly\n    or indirectly, do any of the following\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.wisdom.ai/llms.txt\n  x-probed: https://www.wisdom.ai\n"
source_yaml_url: https://artifacts.apis.io/wisdom-ai/ai-preferences/wisdom-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Wisdom AI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Analytics
- Business Intelligence
- GraphQL
- MCP
- Embedded Analytics
- Agents
- Data
---
