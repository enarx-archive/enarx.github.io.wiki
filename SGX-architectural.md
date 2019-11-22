# Information on Enarx and SGX (Intel)
### Hardware requirements
A system with SGX 2 and EDMM support.

## Attestation overview
* SGX assumes that clients want proof that the application should be allowed to run within the enclave, and therefore applications need to be signed by Intel (or chain does…). 
  * Note that (as of 2017-07-04), as currently implemented in upstream Linux code, this requirement is loosened, and anybody can run anything in the enclave.  
* A common model is for applications to attest from within the enclave by requesting validation from an Intel server online.  Enarx will not use this model, instead relying on Intel's [Data Center Attestation Primitives](https://github.com/intel/SGXDataCenterAttestationPrimitives/blob/master/README.md).
