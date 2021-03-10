Welcome to the LINEAR-project wiki!


Linearization in 5G and beyond is extremely important for Swedish industry. To offer high data rates, there is a demand for AAS which requires high linearity, making lineari-zation necessary. Linearization in this context is quite complex, and as yet many issues in modern AAS are still unsolved. However, we have a very clear system definition to work with, and we also have a clear understanding of the goal, i.e. what the requirements are for a successful imple-mentation. Here we describe the particular structure of the linearization problem we will address, which we will later capitalize on to design low-complex and innovative techniques tailored to the needs in future wideband and multi-antenna systems.

Accurate wideband amplifier modelling: From a circuit perspective an amplifier is a quite sim-ple device, and memory effects and nonlinearity stems from a few imperfect components with rel-atively well-understood behaviour. Despite its relatively simple origin, the multi-band/multi-an-tenna operation cause complicated interactions that traditional amplifier models fail to resolve. In-stead, our strategy is to incorporate our underlying circuit understanding into the modelling and thereby drastically reduce the linearization complexity.

Sparse wideband operation: In a modern base station, multiple frequency bands are used for communication on a variety of standards (GSM, LTE, 5G etc.), altogether covering a wide band-width. At a given time instance, several of these bands are used simultaneously, but it is also
true that the spectrum usage is sparse, and most of the frequency spectrum is actually unused at any given time. A typical situa-tion is as illustrated in the table to the right, where communication occurs in 5 bands simultaneously (marked with green) over a very large band, but where most of the spec-trum is unused. We will exploit the fre-quency sparsity for improved linearization algorithms.

Spatial shaping of distortion: Another as-pect of the new access networks is the ubiq-uitous use of multi-antenna hardware in 5G and beyond. Everything from tens to hun-dreds of antennas will be utilized in the base stations to be deployed. Beamforming3 is enabled by these large-scale AAS, leading to entirely new demands on the linearization algorithms; in particular, we must keep track not only on the amount of nonlinear distortion that is generated on the antenna ports, but also in what directions or positions this distortion is most severe. The distortion will typically be spatially shaped (i.e., stronger in some di-rections than in others), leading to new challenges but also new possibilities. With traditional beamforming techniques, it has been shown that the majority of the spatial distortion is distributed in the direction of the user terminals in the far field, as depicted in figure to the right.

Collaboration: Based on the key topics above, Chalmers, Ericsson and Bluetest together aim to develop linearization solutions for wideband multi-antenna applications. These solutions will be implemented and tested in realistic envi-ronments. The challenges this project addresses requires a very tight collaboration between Ericsson, Bluetest and Chalmers, beyond what has been before. To enable this, we have put together a team with a broad set of competences, from all partners. Our team has world-leading expertise in:

 RF hardware design and measurements

 Antennas: theory, design, measurement and characterization

 Modelling and linearization of power amplifiers

 Statistical signal processing and communication

 Multi-antenna beamforming

 Implementation of access networks

In order to succeed with the project, we will need to develop and assemble techniques from all the above areas of expertise. We will need

 Accurate measurements of extremely wideband amplifiers

3 Beamforming in a modern base station implies operating many antennas in sync, so that the combined signal from many antennas can reach the users phase-coherently. Such operation focus electromagnetic power towards points of interest instead of spreading power in all directions. Also nonlinear distortion can be focused in particular directions, albeit not necessarily the same directions as the useful signal.
Illustration of spatial distribu-tion of signal and distortion at the output of a 100-antenna base station. Blue is desired signal (directed to 4 users) and red is nonlinear distortion, which is notably spatially shaped.

 Circuit-level modelling of power amplifiers

 Algorithms for linearization of a multi-antenna transmitter

 Low-complex algorithms for wideband (or concurrent multiband) linearization

 Over-the-air measurements of RF signals and distortion

Key results from earlier projects will be used, and adapted to the current application. Unique knowledge for this application have to be developed, and we will need entirely new models, algo-rithms, and understanding.

Summary: The structural constraints imposed by the basic amplifier models, the wideband-but-sparse system model, and by the spatial shaping of distortion, can be capitalized upon to design fundamental linearization algorithms able to overcome the complexity difficulties. We show how in the project implementation section.