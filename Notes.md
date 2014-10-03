9/16/14 Notes: 
* in tractor/sdss.py, Brenton implemented a photon count computation that isn't included in the github tractor repo.  This is in the get tractor image dr8 function.  We need to:
  * Verify that this correctly computes photon counts that make up our observations 
  * Decide to put these computations within a single, DESI-MCMC based tractor repo, or to make the calculations outside given the existing tractor.  


10/3/14 Notes: 
* Sources:
  * At some distance and some temperature  
  * The catalog sources in the cat-*-.fits files that dustin is providing give U = (ra, dec) and flux in all five bands (in nanomaggies). 
  flux in counts = (flux in nanomggy / header["CALIB"] + header["SKY"]) * header["GAIN"]
* Celeste model updates: