Welcome to the Essentx Elementaris wiki!

The space is devided into 2 sections.
First contains the general info about the service itself and it's goal.
Second section contains all "How-To" descriptions.

# General

The goal of the service is to ensure following points:

- inventory of sboms
- formal validation of uploaded sbom including vex
- security double check of the provided VEX and components
- essentx trust level for each sbom (our point of view for the whole component)

Remark: The most important point is the SBOM incl. VEX from the vendor.
The service does not modify the delivered SBOM, it will however add additional information in defined circumstances (e.g. additional vulnerabilities, usage of out-dated components).
In general the vendors outlined state is relevant (e.g. if the vendor outlines a component is NOT AFFECTED then the corresponding component is treated as such).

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
The optional parameter projectPath should be used after the SBOM was uploaded. With the projectPath parameter you will be able to get the report even after the 24 hours time period.

## trustlevels

This endpoint is for customer internal development teams to be able to get the trustlevels of our Elementaris service and the customers security team.
The endpoint is only enabled for customer internal development teams as of now.

---

# SBOM requirements

## Format

We currently support only CycloneDX.

## Required information

Following parameter are required by us (mandatory).

- metadata.supplier.contact[].name
- metadata.supplier.contact[].email
- metadata.component.name
- metadata.component.version

The supplier contact information is needed to send an email notification when we scanned the SBOM and found new vulnerabilities for example.

The metadata component name and version are needed to identify the application/container.
In case the component is a container, the name must be either the base name or the full path of the image *without* the repository and image tag.
The version of the component must be the image tag.

Both of these examples are valid (only the relevant metadata fields are shown here):

```
{
  "metadata": {
    "component": {
      "name": "myImageName",
      "version": "v1.0.0"
    }
  }
}
```

```
{
  "metadata": {
    "component": {
      "name": "imagePath/path/myImageName",
      "version": "5-rc1"
    }
  }
}
```

---

# Authorization

You received an API key from us.
You have to use that API key with every API request by providing the key in the header.

There are two ways to authorize yourself at the moment. One of the two is DEPRECATED and will be removed at some point in the future.

- Authorization (DEPRECATED)
- X-API-Key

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
