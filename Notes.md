9/16/14 Notes: 
* in tractor/sdss.py, Brenton implemented a photon count computation that isn't included in the github tractor repo.  This is in the get tractor image dr8 function.  We need to:
  * Verify that this correctly computes photon counts that make up our observations 
  * Decide to put these computations within a single, DESI-MCMC based tractor repo, or to make the calculations outside given the existing tractor.  
