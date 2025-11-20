(Some kind of introduction)
# Key Concepts in PROTzilla
### Step
A step is a singular method or operation that transforms input data (mostly the data table from the previous step) into an output data table, often with plots and graphs that further describe what the transformation of the data did. 
### Sections
Each step belongs to a section. In PROTzilla, there currently exist 4 different section, categorising all steps by similarity. 
The "Importing" section has all steps concerning the import of all kinds of protein and peptide data, aswell as additional metadata.
The "Data Preprocessing" section contains steps that are useful to prepare the data, for example using imputation, normalisation or filtering, before the actual analysis starts.
The "Data Analysis" section provides steps that perform different analyses method.
The "Data Integration" section contains steps that allow additional external data to be used for further analysis.
### Workflow
A workflow is a sequence of steps with set parameters (that can differ from the default values) per step. It does not contain any protein-adjacent data.
### Run
A run is an executed workflow with input data and all produced output files. It also contain its own metadata. The run may only be partially executed, meaning not all steps from the underlying workflow were calculated. 
# Working on a Run
### Start page
(Managing workflows and runs, favorites, tags)

Runs and workflows can be imported and exported, making the sharing of research easy. Runs are exported as .zip-files and must be imported as such, while exported and the to be imported workflows are .yaml files.
### Run page
(Current step with parameter & result as plot & table, sidebar to navigate between steps, calculation states)
# Settings
### Customizing Plot Appearance
### Manage Databases

### PTM Visualization Settings

The settings of the PTM visualizations are controlled via a YAML file. 
An example can be downloaded from the settings page, modified as needed, and then uploaded again.
The settings are made up of three parts:

- modifications that should be displayed
- general color settings
- other settings

**Modifications**

This section consists of a list of modifications, each with associated key-value pairs.
The plots will only show modifications specified in this section, even if additional modifications were identified in the experiment.
(However, a warning will be displayed if more PTMs are found that were not configured.)

Each key of the list should be the name of the modification as found in the evidence.txt.
This then maps to: 
- `name`: a display name used in the plot
- `sites`: the amino acid shorthands where this modification can be found, e.g., `K` or `R`
- `color`: a hexadecimal color code to control how modifications are displayed in plots
- `above_below`: controls if a modification is plotted above or below the protein sequence

**General Color Settings**

- The color of cleavages can be controlled via `cleavage_label_color`. 
  Additionally, `cleavage_scale_color_high`, `cleavage_scale_color_low`, and `cleavage_scale_color_mid` can be used to control color scales used for the cleavages in the Details plot, setting the extrema and midpoint of the color scale.
- Similarly, the color scales for PTMs in the Details plot are controlled by `ptm_scale_color_high`, `ptm_scale_color_low`, and `ptm_scale_color_mid`.
- Different sequence regions (belonging to different isoforms) can be colored by assigning `A` and `B` in `sequence_region_colors` appropriate hex colors. In this case, `A` and `B` have to match the group defined in the metadata file for the regions.
- If you want to use your own colors for groups in the details plot, use `group_label_colors` and add a key-value pair for each group name.

**Other Settings**

- The protein sequence can be displayed vertically instead of horizontally by setting `vertical_orientation` to `false`.
- As implied, `label angles` controls the rotation of labels using an integer number that represents the degree of the angle.


### Further information
# PROTzilla as a command line tool
A command line based runner for PROTzilla workflows is available via `runner_cli.py`. 
It allows you to run PROTzilla workflows from the command line, which can be useful for batch processing or automation tasks. 
The runner calculates a given dataset on a given workflow without the need for a graphical user interface.
It is recommended to adjust one of the template workflows `standard`, `only_import` and `only_import_and_filter_proteins` for your calculation needs via the PROTzilla webpage and then save it as a new workflow with the save icon right of the run's name.

Please be aware of the fact that the template workflows do not have all necessary fields specified and will fail if you try to run them without adjusting them first.

The command line interface can be started with the following command:

```bash
python runner_cli.py -h
```
This will display the help message with all available options and arguments.
An example execution could be like this:

```bash
python runner_cli.py --meta-data-path /path/to/meta_data.csv -n MyRunForTheRunner -d disk -v my_modified_standard_workflow /path/to/proteinGroups.txt
```

This command will run the workflow `my_modified_standard_workflow` on the input file `/path/to/proteinGroups.txt` with the metadata provided in `/path/to/meta_data.csv`. The workflow `my_modified_standard_workflow` will be used, and the run will be saved to disk. The run will be named `MyRunForTheRunner`. During execution more console information is shown due to the `-v` flag.

#### Troubleshooting
Please make sure to not have any spaces in the path to the input files or the workflow name or look up the correct escaping method
for your operating system. These will be handled as separate arguments and will lead to an error.

Errors on run execution will be printed to the console.