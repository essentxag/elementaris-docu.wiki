Welcome to the elementaris wiki!

The space is devided into 3 sections.
First contains the general info about the service itself and it's goal.
Second section contains all "How-To" descriptions and the third one holds the openapi specification.

# General

The goal of the service is to ensure following points:

- inventory of sboms
- formal validation of uploaded sbom including vex
- security double check of the provided VEX and components
- essentx trust level for each sbom (our point of view for the whole component)

Remark: The most important point is the SBOM incl. VEX from the vendor.
The service is only modifying it in defined circumstances (e.g. additional vulnerabilities, usage of out-dated components),
in general the vendors outlined state is relevant (e.g. if the vendor outlines a component is NOT AFFECTED then the corresponding component is treated as such.

---

# Functionality

In perspective of a vendor (delivers the SBOM incl. VEX) the service provides 3 main api endpoints.

## temporary-report

The anaylze (/sbom/temporary-report) endpoint gives the vendor the possibility to check its SBOM incl. VEX
already during develeopment/build process. The analyzed SBOMs are stored for max. 24 hours and then deleted.
The artifacts won't get stored (notarized) within the customers Trustcenter instance.
The endpoint should help the vendor to get feedback about the SBOM quality as early as possible without generating a lot of not needed artifacts.
The temporary report will not do an extensive check of the SBOM as done during uploading but it will give an early indication.

## upload

To upload an SBOM, just use the (/sbom) endpoint.
It enables the vendor to deliver an SBOM (incl. VEX) for a release candidate.
The endpoint has to be used as soon as a software artifact will be delivered to the customer.
In difference to the analyze endpoint the SBOM is not only checked but also stored/notarized within the cuctomers Trustcenter instance.
From this point forward the customer can view the delivered SBOM within the Trustcenter UI and check if the current state is accaptable or not.

## reports

The third api endpoint (/sbom/reports/{id}) delivers the status report of an analyzed SBOM.
The endpoint can be used for both, upload and temporary-report, endpoints to get the detailed report about the delivered SBOM incl. VEX.
It contains also an essentx trust level score to outline the overall quality of the delivered artifact.

---

# Process

## Onboarding

The vendor does need an api key to use the api endpoints.
To get such a key the vendor must be first onboarded via the customer.
As soon as the onboarding has been completed (contractual wise) the vendor can get its api key according to the following documentation:
[How To Get API Key](https://github.com/essentxag/elementaris-docu/wiki/How-To-Get-API-Key)

## Usage

## Update delivered artifact

## Offboarding

## Support
