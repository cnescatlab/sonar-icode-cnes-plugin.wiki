# Overview of Sonar Plug-in ICode CNES architecture

# Packages
## fr.cnes.sonarqube.plugins.icode
Defined all plug-in elements. These elements extends SonarQube and add to it:
* check: Sensor executed by scanners ;
* languages: Specific plug-in languages like Fortran 77, Fortran 90 & Shell ;
* measures: Metrics and computed measures definitions ;
* model : Class to represent i-Code CNES results ;
* rules: i-Code CNES rules definition ;
* settings: Plug-in properties definition.