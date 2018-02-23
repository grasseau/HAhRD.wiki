
## Expected results from the student

 * The student work will be devoted to build a part of a software machinery using CNN to identify clusters of pixels, the  long term objective being to associate the clusters to the detector (HGCAL) in-going particles (not an objective of this GSOC'18). The different developed processes must combine the efficiency in time and the quality of the classification/identification. The programming language to handle this machinery is Python (C++ embedded routines could be developed). The student evaluation will focus on the development part and not on scientific aspects or the classification quality.


## Proposed scheduling
Based on our GSOC'18 proposal and the guidelines below, we (applicants and mentors) must provide a detail scheduling during the 'coding period' with the technology used and the expected production deadline. A first proposal is expected from you **before the March 5th**, next we will iterate and refine the coding period program during the **discussion period until the March 12**.  

For more about the scheduling please see the [GSOC Scheduling](https://developers.google.com/open-source/gsoc/timeline)

Guidelines for the scheduling:
 * coding the filtering part from the events input file with different criteria : particle type, energy, impulsion (select a kind of clusters)
 * coding all the software chain (convolution, pooling, ReLu, NN)
 * using GPUs platforms / optimization (C++ embedded)
 * visualizing the different stages of the chain
 * coding the module which computes the quality of the classification (compare with the current method used)
 * learning step on simple user-cases (for example photons with high energy)
 * Test / Evaluating the quality of the pipeline on simple particles
 * Adjust the Software chain
 * learning step on more complex clusters
 * Test / Evaluating the quality of the pipeline 
 * Adjust the Software chain
 * Combining all the kind of particles (no filtering): learning, test/evaluating the quality, adjust the software pipeline

Other possibilities, other ways to evaluate CNN by structuring images
 * processing by planes (2D-images)
 * processing by energy scales
 * having 2 different processing : one per type of layers (CE-E planes, CE-M planes)
## Evaluating the candidates
Most of you are graduated with a Bachelor's degree Computer Science and undergraduate students in Master's degree. You all know deeply Python, C++, and so on, and providing you a test on CNN, fixing  tools/environments, that could disadvantage the students which are unfamiliar with the given tool-set/environment, is not the best way to select candidate. In this context we are going to ask you some questions about your project view (for example what is in our own opinion the best tool suite to implement CNN, ...). At final, we must provide to GSOC organizers an ordered list of 3 candidates who match well with our proposal.

## Be sure being at full time work during the coding period May 14 - August 16
If not, we will not validate the concerned period. It is not an internship.