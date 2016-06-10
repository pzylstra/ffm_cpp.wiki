This page provides brief instructions for use of the C++ application of the Forest Flammability Model used to do the modelling for the paper 

Zylstra, P., Bradstock, R. A., Bedward, M., Penman, T. D., Doherty, M. D., Weber, R. O., Gill, A. M., Cary, G. J. (2016). Biophysical mechanistic modelling quantifies the effects of plant traits on fire severity: species, not surface fuel loads determine flame dimensions in eucalypt forests. Plos One, In Press.

## Finding code and input files

The code can be accessed [here](https://github.com/pzylstra/ffm_cpp/tree/Zylstra2016), and all input files [here](https://github.com/pzylstra/ffm_cpp/tree/Zylstra2016/data). Input files are numbered by site, and include the suffix 'a' for the inputs to FSL, and 's' for the FS inputs.

# Running the code

1. Pull the code and compile into an exe file
1. Run it from Windows Command prompt using the command:

     FFM [input_file_name.txt] [output_file_name.txt]

# Replicating results in the paper

There are four classes of output - _basic_, _detailed_, _comprehensive_ and _monte carlo_. The input files used in the study are currently set to _comprehensive_, which gives detail of the dynamic flame development through each species of plant. The opening summary for site 2a is:

****** Results ******

Output Level: Comprehensive

Flame length (m)                  Overall:        17.15
                                  Surface:         0.81
                                  Near-surface:    1.06
                                  Elevated:        1.03
                                  Mid-storey:     10.27
                                  Canopy:         16.87

Flame angle (deg)                 Overall:        59.23
                                  Surface:       135.00
                                  Near-surface:  135.00
                                  Elevated:       19.16
                                  Mid-storey:     58.89
                                  Canopy:         53.48

Flame tip height (m)              Overall:        **24.33**
                                  Surface:         0.55
                                  Near-surface:    0.72
                                  Elevated:        1.39
                                  Mid-storey:     10.11
                                  Canopy:         24.33

Flame origin height (m)           Overall:        **18.73**
                                  Surface:         0.00
                                  Near-surface:    0.30
                                  Elevated:        1.11
                                  Mid-storey:      4.38
                                  Canopy:         18.73

Species flame tip heights (m)     Near-surface:    0.72 Poa sieberiana
                                  Elevated:        1.39 Cassinia aculeata
                                  Mid-storey:     10.11 Acacia falciformis
                                  Canopy:         23.61 Eucalyptus macrorhyncha
                                  Canopy:         25.05 Eucalyptus robertsonii

Rate of spread (km/h)             Overall:         8.34
                                  Surface:         0.08
                                  Near-surface:    0.03
                                  Elevated:        0.00
                                  Mid-storey:      0.00
                                  Canopy:          8.34

The values for overall flame tip and origin height are in bold, and the reported height in the paper was the maximum of the two for the site.

