If you are new to the SBOM topic the following page can give a some guidance on how to start generating a SBOM inlucing VEX. 
First some information about the guidelines, standards and formats. From ourr point of view CISA has a good overview about SBOMs, which canbe found here: [CISA - SBOM](https://www.cisa.gov/sbom)

## Standards

From our perspective there are 2 main standards. One is CylconeDx which is fully supported by our Service Elementaris, and the other one is SPDX, which will be supported soon. There are more standards and formats but we do not see a wide distribution of them in the wild. Bare in mind that this is reflecting our opinion.

### CycloneDX
Preferred - 

Reference: [https://cyclonedx.org/](https://cyclonedx.org/)

### SPDX
Not yet supported by the Elementaris Service

Reference: [https://spdx.dev/](https://spdx.dev/)

### Others
There are other standards but as mentioned before, they do not have a wide distribution and therefore we do not cover them.

## Creating your first SBOM including VEX in the CycloneDX format.
### Tooling Option A - trivy
### Tooling Option B - syft/grype/bogrod
### Tooling option C - Various alternatives


## Validate your SBOM
**IMPORTANT** This is a public endpoint and all uploaded SBOMs can be seen by everyone!
You can upload your test SBOM to [https://sbom.sh/](https://sbom.sh/) and validate your format and structure. This is a public endpoint and must not be used for "private or secific" SBOMs due to the fact the results are accessable for everyone. Only use it to get used to the SBOM structure itself.
