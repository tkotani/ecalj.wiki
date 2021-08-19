This is (going to be) main page of the ecalj package, which is a first-principles electronic structure calculations. Unique features are in

**PMT method**
We use the PMT (LMTO+LAPW) method. We found that MTO+APW is good combination to describe materials.
We use very localize MTOs whose range is ~ 1 Bohr. We found APW cutoff is 2\~3 Ry, really helps problem
of MTOs. We are not bothered by the setting of MTOs. 
Number of MTOs per atom is 18~30 dependent on atoms.
So, we can perform very fast calculations 
with such settings in principle (parallelization is missing).

**QSGW**
ecalj has some unique features, 
especially in the quasiparticle self-consitent GW method

