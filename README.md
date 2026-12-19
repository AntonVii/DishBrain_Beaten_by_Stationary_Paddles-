# DishBrain_Beaten_by_Stationary_Paddles-
Kagan et al. (2022) reported that human and mouse
cortical neurons grown \textit{in vitro} learned to
play simulated Pong, as evidenced by improvements
in gameplay performance relative to controls.
Reanalysing performance by serve number rather than
elapsed time, we find that human and mouse cortical
cultures consistently produce unusually long rallies
on the same serves. Examining recordings of the
original gameplay, we find that the angles at which
the ball was served followed a fixed sequence that
differed between stimulated cultures and Rest
controls. The sequence presented to the stimulated
cultures contained particularly easy serves after
the initial five minutes against which subsequent
performance was compared. We trace this discrepancy
to an apparent interaction between the randomisation
of serve angles and the delivery of feedback
stimulation. Reconstructing the original Pong
environment, we show that even a stationary paddle
presented with the same serves exhibits a greater
improvement in performance than either human or
mouse cortical cultures. Our findings suggest that
the reported learning effect is an artefact of the flawed
experimental design rather than a consequence of
neuronal adaptation.

To reproduce our findings please download all three code scripts in the scc folder. 

Furthermore you can access the in_vitro_cells_sentience_main_df.csv from  from the original papers osf site (https://osf.io/5u6qv/overview), and is 
the only file we have chosen to reanalyse from this depository. This file should be placed in the same directory as the programs running!

The raw gameplay files were not published by the original authors in their osf, but 
we gained access to 10 files, from 2023 Telluride Neuromorphic Cognition Engineering Workshop. 
These are formatted as .bin files, and contain frame by frame data about paddle and ball movements.
As of today 18 dec. 2026 they are accesible at: (https://github.com/neuromorphs/BrainDishSiMulator/tree/main/data/cortical_labs_data).
Download these files and place them in a subfolder to the program to run all analysis of serve sequence and simulation of control groups. 
We are currently trying to reach out to Cortical Labs to gain all replays.bin files from all cell and control groups, as well as Reinforcement learning algorithms.

The Analysis_of_serves_and_simulation.ipynb and Visualisation_of_serves.ipynb are dependent on all replays.bin and events.txt being present in the
subfolder as well as in_vitro_cells_sentience_main_df.csv being present in the same folder. To plot the RL - algorithms average rally length, you should 
further access the Output_Files folder from the osf of the 2025 paper "Biological Neurons Compete with Deep Reinforcement Learning in Sample Efficiency in a Simulated Gameworld "  https://osf.io/cnpzf/overview?view_only=a33b7083f78e4c55a20b6c021a695a4a. The folder should be downloaded and placed in the same directory as the code. 

PlottingOfRawServes.ipynb only relies on the in_vitro_cells_sentience_main_df.csv being in the same folder.

The paper and project is currently in its first revised version, and we apologize for the current mess of the code.
If anything is missing, done wrong, or not comprehensible, please contact us at 

awf@math.ku.dk

We have also made visualisations of all available gameplay_data directory, you can find those in the gameplay_gifs folder! We encourage every reader to explore 
some of these to gain an intuition about the pong game. 


