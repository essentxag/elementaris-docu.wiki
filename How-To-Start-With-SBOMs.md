If you are new to the SBOM topic the following page can give a some guidance on how to start generating a SBOM inlucing VEX. 
First some information about the guidelines, standards and formats. From ourr point of view CISA has a good overview about SBOMs, which canbe found here: [CISA - SBOM](https://www.cisa.gov/sbom)

## Standards

From our perspective there are 2 main standards. One is CylconeDx which is fully supported by our Service Elementaris, and the other one is SPDX, which will be supported soon. There are more standards and formats but we do not see a wide distribution of them in the wild. Bare in mind that this is reflecting our opinion.

### CycloneDX
Reference: [https://cyclonedx.org/](https://cyclonedx.org/)
OWASP backed standard for SBOMs and more. Can cover a broad range of SW supply chain topics and is actively developed by the community.
Remark: Preferred standard of the Elementaris service.


### SPDX
Reference: [https://spdx.dev/](https://spdx.dev/)
Is a Linx Foundation® project ([LF Projects](https://www.linuxfoundation.org/projects)) and is also actively developed to cover the SW supply chain requirements.
Remark: Not yet supported by the Elementaris Service


### Others
There are other standards but as mentioned before, they do not have a wide distribution and therefore we do not cover them.

***

## Creating your first SBOM including VEX in the CycloneDX format.
There are various tools available to create an SBOM based on a container image or filesystem. Find below some options, which reflects again an opiniated view from us.

### Tooling Option A - trivy
Reference: [trivy](https://aquasecurity.github.io/trivy/v0.49/)
* First you need to install the trivy cli according to the documentation. 
* Afterwards you can create an SBOM from a container image like the following example for an ubuntu image including vulnerabilities:
`trivy image --scanners vuln --format cyclonedx --output sbom.json ubuntu:latest`
* at the time this documentation was created trivy does not support to create vex information within the sbom, so you need to add it manually, check following link: [trivy vs. vex](https://aquasecurity.github.io/trivy/v0.49/docs/supply-chain/vex/)
* you have to add a vex entry for each vulnerability found like the following example:
`"analysis": {
     "state": "in_triage",
     "detail": "",
     "response": []
  }`


### Tooling Option B - syft/grype/bogrod
Reference: [syft grype bogrod](https://github.com/productaize/bogrod)
With the mentioned 3 tools you can create an sbom, find vulnerabilities and analyze them one by one interactively.
* First you need to execute syft `syft jupyter/base-notebook:ubuntu-20.04 --file releasenotes/sbom/jupyter-base-notebook.syft.json --output json`
* Secondly you need to search for vulnerabilities with grype: `grype sbom:releasenotes/sbom/jupyter-base-notebook.syft.json --file releasenotes/sbom/jupyter-base-notebook.cdx.json --output embedded-cyclonedx-vex-json`
* Third you need to analyze all found vulnerabilities with bogrod: `bogrod --work -S releasenotes/sbom/jupyter-base-notebook.cdx.json --vex-file releasenotes/sbom/vex.yaml --update-vex --merge-vex`
Remark: Please check the github page of the project for more details. This description yould only gives you some kind of a jumpstart.


### Tooling option C - Various alternatives
There are several alternatives which may fit your requirements better then the once outlined here. Please check the following sites for further information.

References: 
* [CycloneDX - Tool Center](https://cyclonedx.org/tool-center/)
* [SPDX Tools](https://spdx.dev/use/tools/)


***

## Validate your SBOM
**IMPORTANT** This is a public endpoint and all uploaded SBOMs can be seen by everyone!
You can upload your test SBOM to [https://sbom.sh/](https://sbom.sh/) and validate your format and structure. This is a public endpoint and must not be used for "private or secific" SBOMs due to the fact the results are accessable for everyone. Only use it to get used to the SBOM structure itself.
