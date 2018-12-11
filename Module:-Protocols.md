# Role
With SXP users can publish what they have to offer, and find what meets their demands. At some point a deal may be found, and formalized into a contract. Hence the need for contract signing protocols. These are not an easy matter. They are described in this Wiki. Currently, this package contains an implementation of the two-party version of this protocol.
# api
* `EstablisherContract` allows to create, edit, and sign contracts. It uses a ContractEntity to store data in db.
* `Establisher` allows the signing of a contract
* `EstablisherListener` is triggered when a contract status is changed (used to inform user when signature cancelled or finalized)
# implementation
* `sigma` implements sigma basis. The main parts of the sigma protocol are located in `sigma.Sender`, `sigma.Receiver`, `Trent` and the subpackage `steps` which contains the different part of the sigma protocol. All those classes use entities stored in `model.entity.sigma`.
* `SigmaEstablisher` implements sigma protocols.


La fiabilité de notre méthode du choix du TTP repose sur la difficulté du problème de logarithme discret. Si l'utilisateur A et l'utilisateur B veulent signer un contrat, le choix du TTP se fait comme suit: 

1. A et B se met d'accord sur un grand nombre premier P ou le probléme du logarithme discret est difficile et un générateur G du groupe cyclique **Z/pZ**.
2. A tire aléatoirement un nombre **r<sub>a</sub>** entre 1 et (P-1) et calcule **G<sup>r<sub>a</sub></sup> mod P** qu' il l'envoie à B. de meme B tire aléatoirement un nombre **r<sub>b</sub>** entre 1 et (P-1) et calcule **G<sup>r<sub>b</sub></sup> mod P** qu' il l'envoie à A.

3. A calcul le **(G<sup>r<sub>b</sub></sup>)<sup>r<sub>a</sub></sup> mod P** et B calcul  **(G<sup>r<sub>a</sub></sup>)<sup>r<sub>b</sub></sup> mod P**

4. A et B échangent leur nombre aléatoire **r<sub>a</sub>** et **r<sub>b</sub>**.

5. A vérifie si   **(G<sup>r<sub>b</sub></sup>)<sup>r<sub>a</sub></sup> mod P** = **(G<sup>r<sub>a</sub></sup>)<sup>r<sub>b</sub></sup> mod P** et B vérifie si **(G<sup>r<sub>a</sub></sup>)<sup>r<sub>b</sub></sup> mod P** = **(G<sup>r<sub>b</sub></sup>)<sup>r<sub>a</sub></sup> mod P** [ si oui passant à l'étape 6 ]

6. le numéro du TTP est **r<sub>a</sub>+r<sub>b</sub> mod N**

![](https://drive.google.com/file/d/1szd75zuVIRjygOR2nRYlLsRDBlCP7I-2)