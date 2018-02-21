The High Granularity CALorimeter (HGCAL) is a project of a new subdetector for the Compact Muon Solenoid detector at the Large Hadron Collider (LHC).

![cms](https://github.com/grasseau/test/blob/master/Documentation/cms-detector.png)

The Compact Muon Solenoid is one of the two multi-purpose detectors collecting the information of the collisions (mostly proton-proton) produced by the LHC. It has been taking data since 2009. At the end of 2023, the current endcap calorimeters will have to be replaced. Indeed, due to the irradiation caused by the particles, the intrinsic properties will be too degraded for the next high luminosity data-taking period. The calorimeter is in charge of measuring the energy and the positions of the particles that enter into the detector. The calorimeter brings as well information on the type of particles (photon or electron or hadrons).
The measurement is a destructive measurement in the sense that the initial particle is destroyed in the process. A first interaction with the absorber material of the detector, creating daughter particles that will in-turn interact and produce other particles. It thus creates a "shower" of particles. The process stops when the energies of the particles of the shower are too small to interact. The daughter particles deposit is detected in the active parts of the detector, which mostly consists of silicon censors in the case of HGCAL.

![cms](https://github.com/grasseau/test/blob/master/Documentation/hgcal-detector.png)

The detector is organized in layers: 28 layers in the CE-E part, which is in pure silicon, and 12+12 layeres in the CE-H part. There are actually two HGCAL detectors, one located at z>0z>0, the other at z<0z<0. Only the z>0z>0 endcap is represented above.

![cms](https://github.com/grasseau/test/blob/master/Documentation/hgcal-plane.png)

The censors have a hexagonal geometry and they grouped into bigger hexagons (see the picture above).

The showers of electromagnetic particles (electrons, positrons, photons) are located within the CE-E part 

![cms](https://github.com/grasseau/test/blob/master/Documentation/hgcal-particle.png)


![cms](https://github.com/grasseau/test/blob/master/Documentation/hgcal-hadron.png)
![cms](https://github.com/grasseau/test/blob/master/Documentation/hgcal-particle.png)

The hadron showers (pions, kaons, neutrons, protons, etc..) develop deeper in the calorimeter and are subjects to fluctuations and can give rise to secondary showers. 

![cms](https://github.com/grasseau/test/blob/master/Documentation/hgcal-hadron.png)

The proton-proton collisions producing the rare processes the physicists are interested in usually feature between tens and hundreds of particules that should all be reconstructed individually. There are however multiple additional proton-proton collisions occuring at each bunnch crossing. In the future data-taking conditions of HGCAL, there will be ~200 pile-up events. As a result, there will be thousands of particles impiging the calorimeters and creating (low energy) showers therein.

The reconstruction program is in charge of reconstructing the showers. The information is combined with the tracker information; this combination process is not in the scope of this project. In the default reconstruction of CMS, clusters of adjacent hits are built. The clusters thus reconstructed are supposed to correspond to the showers of the impiging particles. The energy, EE, of a cluster is computed by simply summing the energies of the hits attributed to that cluster. Sometimes, we will use the wording "transverse energy", ETET. The energy and the transverse energies are measured in GeVGeV. 

![cms](https://github.com/grasseau/test/blob/master/Documentation/hgcal-detector.png)





The hadron showers (pions, kaons, neutrons, protons, etc..) develop deeper in the calorimeter and are subjects to fluctuations and can give rise to secondary showers. 

![cms](https://github.com/grasseau/test/blob/master/Documentation/hgcal-hadron.png)

The proton-proton collisions producing the rare processes the physicists are interested in usually feature between tens and hundreds of particules that should all be reconstructed individually. There are however multiple additional proton-proton collisions occuring at each bunnch crossing. In the future data-taking conditions of HGCAL, there will be ~200 pile-up events. As a result, there will be thousands of particles impiging the calorimeters and creating (low energy) showers therein.

The reconstruction program is in charge of reconstructing the showers. The information is combined with the tracker information; this combination process is not in the scope of this project. In the default reconstruction of CMS, clusters of adjacent hits are built. The clusters thus reconstructed are supposed to correspond to the showers of the impiging particles. The energy, EE, of a cluster is computed by simply summing the energies of the hits attributed to that cluster. Sometimes, we will use the wording "transverse energy", ETET. The energy and the transverse energies are measured in GeVGeV. 
