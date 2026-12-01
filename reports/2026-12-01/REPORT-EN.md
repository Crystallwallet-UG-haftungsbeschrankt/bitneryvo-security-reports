# BitNeryvo - First Successful RNG Capture

**1 December 2026**

## Raw data captured on the laboratory board

The first complete capture of the hardware random number generator succeeded on a separate laboratory board. The laboratory program ran in RAM. It captured 1,000,128 raw bits in 125,016 bytes in RAW100_STREAM mode. The capture contained 511,989 zero bits and 488,139 one bits. It showed no dropped samples, no reported error flags and no repeated 192-bit blocks. Checksums and sample counts were recomputed separately on the PC from the capture data and compared with the measurement record.

In raw-data mode, the random number generator's internal health tests and conditioning were bypassed. The collector still checked status, configuration, data volume and time limits.

## Exploratory assessment

In the assessment of this capture with the official NIST non-IID tool, the compression estimator gave the lowest result, H_original = 0.793137 bits per raw sample.

Qualification under NIST SP 800-90B still requires, among other things, confirmation of the physical sample order, a source model, genuine source restart series, and assessment of operating conditions and conditioning. The mapping of the raw samples to the production path remains unverified. This single capture provides an exploratory estimate and does not establish 256 bits of physical min-entropy for the 32-byte wallet output.

## Public references

- [NIST SP 800-90B on entropy sources](https://doi.org/10.6028/NIST.SP.800-90B)
- [NIST SP 800-90B Entropy Assessment Tool](https://github.com/usnistgov/SP800-90B_EntropyAssessment)

The measurement values come from the laboratory record of 1 December 2026.

© 2026 Crystallwallet UG (haftungsbeschränkt) · TEDDYSOLUTIONS
