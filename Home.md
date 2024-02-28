Welcome to the ids-basecamp wiki!

# Overview over the IDS Basecamp components

- Primary Components
  - [Connector](https://github.com/ids-basecamp/connector)
  - [Broker](https://github.com/ids-basecamp/broker): Originates from the [eclipse-edc/FederatedCatalog](https://github.com/eclipse-edc/FederatedCatalog), adapted for IDS RAM 4 (supports `ConnectorAvailable` & `ConnectorUnavailable` messages)
  - [ClearingHouse](https://github.com/ids-basecamp/clearinghouse): Originates from MDS Clearinghouse, originally based on [Fraunhofer-AISEC/ids-clearing-house-service](https://github.com/Fraunhofer-AISEC/ids-clearing-house-service)
  - [DAPS](https://github.com/ids-basecamp/daps)
  - [CA](https://github.com/ids-basecamp/ca)
- Secondary Components: Forked dependencies. Enables us to do bug fixes
  - [edc-fork](https://github.com/ids-basecamp/edc-fork): Fork of the EDC-Connector Framework ([eclipse-edc/Connector](https://github.com/eclipse-edc/Connector))
  - [edc-extensions-fork](https://github.com/ids-basecamp/edc-extensions-fork): Fork of the [sovity/edc-extensions](https://github.com/sovity/edc-extensions)
  - [ids-infomodel-java](https://github.com/ids-basecamp/ids-infomodel-java): Fork and building setup of the IDS InfoModel source code
  - [gradle-plugins-fork](https://github.com/ids-basecamp/gradle-plugins-fork): Fork of [eclipse-edc/GradlePlugins](https://github.com/eclipse-edc/GradlePlugins)
  - 