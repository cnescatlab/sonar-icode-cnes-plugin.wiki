# Continuous Integration

## Configure Travis badge

Travis badge: [![Build Status](https://travis-ci.org/lequal/sonar-icode-cnes-plugin.svg?branch=master)](https://travis-ci.org/lequal/sonar-icode-cnes-plugin)

Travis allow you to add a Travis build badge easily:
 1. Select your plugin into Travis
 2. Left click on the Project badge
 3. Copy the URL and past it into braces after '[![Build Status]' badge definition
 4. Close the badge definition and add a link to the Travis project

## Configure SonarCloud badge

SonarCloud badge: ![SonarQube Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=fr.cnes.sonarqube.plugins%3Asonar-icode-plugin&metric=alert_status)
![SonarQube Bugs](https://sonarcloud.io/api/project_badges/measure?project=fr.cnes.sonarqube.plugins%3Asonar-icode-plugin&metric=bugs)
![SonarQube Coverage](https://sonarcloud.io/api/project_badges/measure?project=fr.cnes.sonarqube.plugins%3Asonar-icode-plugin&metric=coverage)
![SonarQube Technical Debt](https://sonarcloud.io/api/project_badges/measure?project=fr.cnes.sonarqube.plugins%3Asonar-icode-plugin&metric=sqale_index)

SonarCloud allow you to add a Quality Gate status badge easily:
1. Select your project into SonarCloud
2. Edit the SonarCloud project URL and copy id parameter: 'https://sonarcloud.io/dashboard?id=fr.cnes.sonarqube.plugins%3Asonar-icode-cnes-plugin'
3. Start the badge definition: '[![SonarQube](https://sonarcloud.io/api/badges/gate?key='
4. Path the id parameter value: 'fr.cnes.sonarqube.plugins%3Asonar-icode-cnes-plugin')]
5. Close the badge definition: ')]' and add the link to the SonarCloud  project