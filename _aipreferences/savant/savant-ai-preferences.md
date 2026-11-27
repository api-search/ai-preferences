---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Site through automated or non-human means, whether through a bot, script, or otherwise, except for integrations expressly authorized by us
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Site uses artificial intelligence, including large language models, to generate responses, summaries, and other outputs based on Customer Data, Contributions, and other inputs
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://heysavant.com
  train_ai:
    stance: conditional
    text: We do not use Customer Data to train, fine-tune, or otherwise improve general-purpose machine learning models, except (i) where you have provided express opt-in consent or (ii) where the data has been aggregated or de-identified such that it can no longer reasonably be associated with you, your organization, or any individual.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Savant
provenance_date: '2026-11-10'
provider_name: Savant
provider_slug: savant
slug: savant-ai-preferences
source_date: '2026-11-10'
source_filename: savant-ai-preferences.yml
source_heading: AI Preferences
source_page: https://heysavant.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Savant\naid: savant\nurl: https://heysavant.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not use Customer Data to train, fine-tune, or otherwise improve general-purpose machine learning models,\n    except (i) where you have provided express opt-in consent or (ii) where the data has been aggregated or de-identified\n    such that it can no longer reasonably be associated with you, your organization, or any individual.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Site uses artificial intelligence, including large language models,\
  \ to generate responses, summaries,\n    and other outputs based on Customer Data, Contributions, and other inputs\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: you will not access the Site through automated or non-human means, whether through a bot, script, or otherwise,\n    except for integrations expressly authorized by us\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://heysavant.com\n"
source_yaml_url: https://artifacts.apis.io/savant/ai-preferences/savant-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Savant's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Knowledge Management
- Artificial Intelligence
- AI Agents
- Enterprise Knowledge
- Operational Memory
- Y Combinator
---
