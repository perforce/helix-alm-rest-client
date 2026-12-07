![Support](https://img.shields.io/badge/Support-Community-yellow.svg)
# Perforce ALM REST Client API
## Overview
The halm-rest-client-api is the starting point for building a complete standalone Java client that can be used to directly interact with the Perforce ALM (formerly Helix ALM) REST API. [Learn more](https://www.perforce.com/products/helix-alm) about Perforce ALM.

The halm-rest-client-api is used by the [Perforce ALM Jenkins Plugin]() to submit test results to the Perforce ALM REST API. See the [Perforce ALM help](https://help.perforce.com/alm/help.php?product=helixalm&type=web&topic=JenkinsPlugin) for information about using the plugin.

Maintained by [Perforce Software](https://www.perforce.com/).

## Requirements
* [Perforce/Helix ALM 2022.2 Server](https://www.perforce.com/downloads/helix-alm) or later
* [Perforce/Helix ALM REST API 2022.2](https://www.perforce.com/downloads/helix-alm) or later. Installed with the Perforce ALM Server.

## License
[MIT License](LICENSE.txt)

# Support
The halm-rest-client is a community-supported project and is not officially supported by Perforce.

Pull requests and issues are the responsibility of the project's moderators. This may be a vetted individual or team
with members outside of the Perforce organization. Perforce does not officially support these projects, therefore all
issues should be reported and managed via GitHub (not via Perforce's standard support process).

# Build
To build, use:
`./gradlew.bat build`

## Versioning
When publishing, update `currentVersion` in the local project's `gradle.properties` file.

We follow semantic versioning for Major - Minor - Patch:
* Major = Breaking
* Minor = Additive
* Patch = Bugfix

## Testing
This project has two test modes:
* ./gradlew.bat test
* ./gradlew.bat integrationTest

### test
Runs the build in unit tests.

### integrationTest
Runs a series of integration tests with the Perforce ALM REST API. This expects a Perforce ALM REST API and Perforce ALM Server to be running, and the ALM Server to have the sample projects loaded.
