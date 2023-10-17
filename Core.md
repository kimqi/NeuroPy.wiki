# Animal [(animal.py)](https://github.com/kimqi/NeuroPy/blob/main/neuropy/core/animal.py)
Represents an experimental subject, storing attributes about the animal and associated experiment.

## Attributes
- name (str, optional): Name of the animal.
- alias (str, optional): Alias or another identifier for the animal.
- sex (str, optional): Gender of the animal.
- weight (float, optional): Weight of the animal in grams during the recording session.
- day (str, optional): Day of the experiment.
- start (pd.Timestamp, optional): Start time of the experiment.
- stop (pd.Timestamp, optional): End time of the experiment.
- experimenter (str, optional): Name of the experimenter.
- experiment (str, optional): Name of the experiment.
- track (str, optional): Type of track used.
- brain_region (str, optional): Implanted brain regions.
- probe (str, optional): Probes used.
- metadata (dict, optional): Any additional information or metadata.

## Methods
## Methods
**plot_rois(...) -> Tuple\[plt.Figure, plt.Axes, List\]:** 
- Plots regions of interest (ROIs) based on several optional parameters including labels, axes, mask plotting, and highlighting.

**max_proj() -> Any:**
- Returns the maximum projection for the session. It appears to grab this data from an external directory.

**roi_com(neuron_inds=None) -> np.ndarray:** 
- Returns the center-of-mass of all neuron ROIs.

**min_proj(proj_type: str) -> Any:** 
- Returns the appropriate minimum projection.

**plot_proj(proj_type: str, ax=None, flip_yaxis=False):** 
- Plots the specified type of projection.

**plot_rois_with_min_proj(...):** 
- Plots ROIs over the maximum projection alongside the minimum projection. This is primarily used for data quality control purposes.

**plot_traces():** 
- Placeholder method intended to plot traces. Implementation in this file does nothing.

**plot_traces_and_ROIs():** 
- Placeholder method intended to plot both traces and ROIs. Current implementation does nothing.

**quick_merge(unit_ids: list, method="max") -> CaNeurons:** 
- Quickly merges units post-hoc. The method allows for merging of multiple neuron units either based on the maximum value or other methods (although only "max" is implemented currently).


## Usage Example
```
# Assuming the Animal class is available and other necessary imports are done

# Create an Animal instance
a = Animal(name="Luna", sex="Female", weight=500.0, experimenter="Dr. Smith")

# Convert the Animal instance to a DataFrame
df = a.to_dataframe()
print(df)
```

## Notes
- A commented-out static method from_dict exists in the provided code. If uncommented, you could create an Animal instance from a dictionary.
- Some methods or functionality might require additional explanation or are placeholders (like write_csv), which would need further implementation to be functional.

---------------------------------------------------------------------------------------------------------
# CaNeurons 
This class represents calcium imaging data, associated labels, raw traces, and other related properties. It extends from the DataWriter class, which seems to be imported from neuropy.core.datawriter.

## Attributes
- S, C, A, YrA (np.ndarray): Calcium imaging data arrays.
- trim (dict or None): Information for trimming data.
- t (various types, optional): Time associated with the data.
- sampling_rate (int, default: 15): Sampling rate for the calcium imaging data.
- neuron_ids (various types, optional): IDs referencing original numbers from minian output.
- neuron_type (various types, optional): Type or classification of the neuron.
- metadata (various types, optional): Additional metadata associated with the data.
- basedir (str or Path, optional): Base directory for the data.
- posthocmerge (dict or None, optional): Information regarding post-hoc merging of data.

## Methods
**plot_rois(...) -> Tuple\[plt.Figure, plt.Axes, List\]:** 
- Plots regions of interest (ROIs) based on several optional parameters including labels, axes, mask plotting, and highlighting.
**max_proj() -> Any:**
- Returns the maximum projection for the session. It appears to grab this data from an external directory.
**roi_com(neuron_inds=None) -> np.ndarray:** 
- Returns the center-of-mass of all neuron ROIs.
**min_proj(proj_type: str) -> Any:** 
- Returns the appropriate minimum projection.
**plot_proj(proj_type: str, ax=None, flip_yaxis=False):** 
- Plots the specified type of projection.
**plot_rois_with_min_proj(...):** 
- Plots ROIs over the maximum projection alongside the minimum projection. This is primarily used for data quality control purposes.
**plot_traces():** 
- Placeholder method intended to plot traces. Implementation in this file does nothing.
**plot_traces_and_ROIs():** 
- Placeholder method intended to plot both traces and ROIs. Current implementation does nothing.
**quick_merge(unit_ids: list, method="max") -> CaNeurons:** 
- Quickly merges units post-hoc. The method allows for merging of multiple neuron units either based on the maximum value or other methods (although only "max" is implemented currently).

## Usage Example
```
# Assuming the CaNeurons class and necessary imports are available

# Create a CaNeurons instance
data = CaNeurons(S=np.array([...]), C=np.array([...]), A=np.array([...]), YrA=np.array([...]))

# Plot regions of interest
data.plot_rois(neuron_inds=[0, 1, 2], label=True)
```

## Notes
- Some functions within the class rely on external utilities and functions such as load_variable, detect_roi_edges, detect_roi_centroid, and flatten.

---------------------------------------------------------------------------------------------------------
