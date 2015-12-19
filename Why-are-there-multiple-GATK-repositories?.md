We distinguish "Classic GATK" (major versions 1 through 3) and GATK 4, the next generation of GATK tools.

----

## "Classic GATK" (major versions 1 through 3)

We provide the current GATK source code through two publicly accessible Github repositories: [broadgsa/gatk](https://github.com/broadgsa/gatk) and [broadgsa/gatk-protected](https://github.com/broadgsa/gatk-protected). 

###1. [broadgsa/gatk](https://github.com/broadgsa/gatk)

This repository contains the code corresponding to the core GATK development framework, including the GATK engine and many utilities, which third-party developers can use to develop their own GATK-based analysis tools. Be advised however that support for development using this framework is being discontinued. 

All the code in this repository is open-source under the [MIT license](https://tldrlegal.com/license/mit-license). The full text of the license can be viewed [here](https://github.com/broadinstitute/gsa-unstable/blob/master/licensing/public_license.txt).

###2. [broadgsa/gatk-protected](https://github.com/broadgsa/gatk-protected)

This repository contains the code corresponding to the `GenomeAnalysisTK.jar` file that we distribute to our users, containing the GATK engine and all analysis tools. 

This includes the code in [broadgsa/gatk](https://github.com/broadgsa/gatk) under the MIT license, plus tools and utilities that are under a more restrictive [license](http://www.broadinstitute.org/gatk/gatklicense.htm) that prohibits commercial/for-profit use. Anyone interested in accessing the protected code for commercial/for-profit purposes should contact our licensing department (softwarelicensing@broadinstitute.org) to inquire about licensing terms.

----

## GATK 4+

The code for GATK 4+, currently available as an alpha preview, is accessible through two publicly accessible Github repositories: [broadinstitute/gatk](https://github.com/broadinstitute/gatk) and [broadinstitute/gatk-protected](https://github.com/broadinstitute/gatk-protected). The division is also based on having two different licenses, like Classic GATK, but in this case the repositories are complementary; there is no code shared between them.

###1. [broadinstitute/gatk](https://github.com/broadinstitute/gatk)

This repository contains the code corresponding to the core GATK 4+ development framework, including the new GATK engine and many utilities, which third-party developers can use to develop their own GATK-based analysis tools. We encourage developers to use this new framework for development and we welcome feedback regarding features and development support.

All the code in this repository is open-source under a [BSD license](https://tldrlegal.com/license/bsd-3-clause-license-(revised)). The full text of the license can be viewed [here](https://github.com/broadinstitute/gatk/blob/master/LICENSE.TXT). 

###2. [broadinstitute/gatk-protected](https://github.com/broadinstitute/gatk-protected)

This repository contains the code for key analysis tools that are covered under a more restrictive [license](https://github.com/broadinstitute/gatk-protected/blob/master/LICENSE.txt) that prohibits commercial/for-profit use. Anyone interested in accessing the protected code for commercial/for-profit purposes should contact our licensing department (softwarelicensing@broadinstitute.org) to inquire about licensing terms.
