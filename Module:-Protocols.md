# Role
With SXP users can publish what they have to offer, and find what meets their demands. At some point a deal may be found, and formalized into a contract. Hence the need for contract signing protocols. These are not an easy matter. They are described in this Wiki. Currently, this package contains an implementation of the two-party version of this protocol.
# api
* `EstablisherContract` allows to create, edit, and sign contracts. It uses a ContractEntity to store data in db.
* `Establisher` allows the signing of a contract
* `EstablisherListener` is triggered when a contract status is changed (used to inform user when signature cancelled or finalized)
# implementation
* `sigma` implements sigma basis. The main parts of the sigma protocol are located in `sigma.Sender`, `sigma.Receiver`, `Trent` and the subpackage `steps` which contains the different part of the sigma protocol. All those classes use entities stored in `model.entity.sigma`.
* `SigmaEstablisher` implements sigma protocols.


The reliability of our TTP selection method is based on the difficulty of the discrete logarithm problem. If user A and user B want to sign a contract, the choice of TTP is as follows:

1. A and B agree on a large prime number P where the problem of discrete logarithm is difficult and a generator G of the cyclic group **Z/pZ**.
2. A randomly draws a number **r<sub>a</sub>** between 1 and (P-1) and calculates  **G<sup>r<sub>a</sub></sup> mod P** that he sends to B. Similarly B randomly draws a number **r<sub>b</sub>** between 1 and (P-1) and calculates **G<sup>r<sub>b</sub></sup> mod P** that he sends to A.
3. A calculates **(G<sup>r<sub>b</sub></sup>)<sup>r<sub>a</sub></sup> mod P** and B calculates **(G<sup>r<sub>a</sub></sup>)<sup>r<sub>b</sub></sup> mod P**
4. A and B exchange their random number **r<sub>a</sub>**and **r<sub>b</sub>**.
5. A satisfies when  **(G<sup>r<sub>b</sub></sup>)<sup>r<sub>a</sub></sup> mod P** = **(G<sup>r<sub>a</sub></sup>)<sup>r<sub>b</sub></sup> mod P** and B satisfies when **(G<sup>r<sub>a</sub></sup>)<sup>r<sub>b</sub></sup> mod P** = **(G<sup>r<sub>b</sub></sup>)<sup>r<sub>a</sub></sup> mod P** [if yes, we proceed to step 6]
6. the TTP number is **(r<sub>a</sub>+r<sub>b</sub>) mod N** [N is the number of potential TTP choices]


![](https://github.com/Donche/SXP/blob/master/docs/images/TTP.jpg)