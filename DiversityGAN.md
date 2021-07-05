DiversityGAN

https://arxiv.org/pdf/1911.12736.pdf

![DiversityGAN:](https://user-images.githubusercontent.com/14823455/124464433-dbf78300-dd9c-11eb-81a5-e2529bad34d2.png)

The main idea is to Extend the GAN framework with a latent(z_h , z_l -> low-dimensional approximate semantic) space and shape that space to capture semantics such as merging and turning. Sample from this space in a way that mimics the predicted distribution, but allows us to control coverage of semantically distinct outcomes.

Trajectories encoded with trajnet (series of fully connected layers). Nearby lanes represented via their polynomial coefficients, coefficients are fed to the network as an input vector via a simple nonlinear fully connected network, which outputs a map 
embedding vector. Later LSTM network encodes spatial and map embedding vectors into hidden state vector, And
**latent state vector**(which is actually new here) is Created, (z_h , z_l ): z_h - represents high-level information, such as maneuvers, whereas z_l - represents fine trajectory information. And encourage z_H , z_L to be uncorrelated, and z_H to separate semantically different trajectories (encourage by losses).

Labels is created with set of classifiers, they check for specific high-level trajectory features, and each of them outputs a ternary bit representing whether the feature exists, does not exist, or is unknow. Features are: accelerate, decelerate, turn left, turn right, lane follow, and lane change.

Sampling approach:
* generate N_all samples
* select subset of N representatives using the Farthest Point Sampling ([FPS](https://www.sciencedirect.com/science/article/pii/0304397585902245)) algorithm
* Compute Voronoi weights
* Decode prediction


![DiversityGAN_sampling](https://user-images.githubusercontent.com/14823455/124467174-2af2e780-dda0-11eb-933e-219b18d81605.png)