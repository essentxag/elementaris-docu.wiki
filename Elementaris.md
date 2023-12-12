Welcome to the elementaris wiki!

The space is devided into 3 sections. First contains the general info about the service itself and it's goal. Second section contains all "How-To" descriptions and the third one holds the openapi specification.

# General

The goal of the service is to ensure following points:
* inventory of sboms
* formal validation of uploaded sbom including vex
* security double check of the provided VEX and components
* essentx trust level for each sbom (our point of view for the whole component)

Remark: The most important point is the SBOM incl. VEX from the vendor. The service is only modifying it in defined circumstances (e.g. additional vulnerabilities, usage of out-dated components), in general the vendors outlined state is relevant (e.g. if the vendor outlines a component is NOT AFFECTED then the corresponding component is treated as such.

# Functionality
In perspective of a vendor (delivers the SBOM incl. VEX) the service provides 3 main functions.
## analyze
tbd
## upload
tbd
## getStatus
tbd
