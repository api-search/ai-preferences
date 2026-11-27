---
api_specs:
- filename: channel99-ad-accounts-api-openapi.yml
  format: yaml
  label: Channel99 Ad Accounts API
  slug: channel99-ad-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channel99/openapi/channel99-ad-accounts-api-openapi.yml
- filename: channel99-ad-campaign-groups-api-openapi.yml
  format: yaml
  label: Channel99 Ad Campaign Groups API
  slug: channel99-ad-campaign-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channel99/openapi/channel99-ad-campaign-groups-api-openapi.yml
- filename: channel99-ad-campaigns-api-openapi.yml
  format: yaml
  label: Channel99 Ad Campaigns API
  slug: channel99-ad-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channel99/openapi/channel99-ad-campaigns-api-openapi.yml
- filename: channel99-ad-groups-api-openapi.yml
  format: yaml
  label: Channel99 Ad Groups API
  slug: channel99-ad-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channel99/openapi/channel99-ad-groups-api-openapi.yml
- filename: channel99-ad-units-api-openapi.yml
  format: yaml
  label: Channel99 Ad Units API
  slug: channel99-ad-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channel99/openapi/channel99-ad-units-api-openapi.yml
- filename: channel99-ads-api-openapi.yml
  format: yaml
  label: Channel99 Ads API
  slug: channel99-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channel99/openapi/channel99-ads-api-openapi.yml
- filename: channel99-audiences-api-openapi.yml
  format: yaml
  label: Channel99 Audiences API
  slug: channel99-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channel99/openapi/channel99-audiences-api-openapi.yml
- filename: channel99-auth-api-openapi.yml
  format: yaml
  label: Channel99 Auth API
  slug: channel99-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channel99/openapi/channel99-auth-api-openapi.yml
- filename: channel99-channels-api-openapi.yml
  format: yaml
  label: Channel99 Channels API
  slug: channel99-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channel99/openapi/channel99-channels-api-openapi.yml
- filename: channel99-companies-api-openapi.yml
  format: yaml
  label: Channel99 Companies API
  slug: channel99-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channel99/openapi/channel99-companies-api-openapi.yml
- filename: channel99-health-api-openapi.yml
  format: yaml
  label: Channel99 Health API
  slug: channel99-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channel99/openapi/channel99-health-api-openapi.yml
- filename: channel99-impressions-api-openapi.yml
  format: yaml
  label: Channel99 Impressions API
  slug: channel99-impressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channel99/openapi/channel99-impressions-api-openapi.yml
- filename: channel99-intents-api-openapi.yml
  format: yaml
  label: Channel99 Intents API
  slug: channel99-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channel99/openapi/channel99-intents-api-openapi.yml
- filename: channel99-ip-lookup-api-openapi.yml
  format: yaml
  label: Channel99 IP Lookup API
  slug: channel99-ip-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channel99/openapi/channel99-ip-lookup-api-openapi.yml
- filename: channel99-pageviews-api-openapi.yml
  format: yaml
  label: Channel99 Pageviews API
  slug: channel99-pageviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channel99/openapi/channel99-pageviews-api-openapi.yml
- filename: channel99-vendors-api-openapi.yml
  format: yaml
  label: Channel99 Vendors API
  slug: channel99-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channel99/openapi/channel99-vendors-api-openapi.yml
- filename: channel99-visits-api-openapi.yml
  format: yaml
  label: Channel99 Visits API
  slug: channel99-visits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/channel99/openapi/channel99-visits-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (d) use any robot, spider, site search/retrieval application, or other manual process or automatic device or application or extraction tool to access, monitor, copy, use, download, retrieve, index, extract, scrape, data mine, interact, overload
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
    llms_txt_url: https://gist.githubusercontent.com/myatman2014/6789e78c263bb8d7aaf8aaefafa44ad6/raw/53f762ee3c915922a71a87b1f72eeaa028a87771/llms.txt
    x-probed: https://channel99.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Channel99
provenance_date: '2026-11-09'
provider_name: Channel99
provider_slug: channel99
slug: channel99-ai-preferences
source_date: '2026-11-09'
source_filename: channel99-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.channel99.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Channel99\naid: channel99\nurl: https://www.channel99.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (d) use any robot, spider, site search/retrieval application, or other manual process or automatic device\n    or application or extraction tool to access, monitor, copy, use, download, retrieve, index, extract, scrape,\n    data mine, interact, overload\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://gist.githubusercontent.com/myatman2014/6789e78c263bb8d7aaf8aaefafa44ad6/raw/53f762ee3c915922a71a87b1f72eeaa028a87771/llms.txt\n  x-probed: https://channel99.com\n"
source_yaml_url: https://artifacts.apis.io/channel99/ai-preferences/channel99-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Channel99's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Marketing
- Analytics
- Attribution
- B2B
- Advertising
- Marketing Technology
- Artificial Intelligence
- Account Based Marketing
- Reporting
- MCP
- Intent Data
- Account Identification
- Data Export
---
