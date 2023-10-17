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
**to_dataframe() -> pd.DataFrame:**
- Returns a DataFrame representation of the Animal instance.
- The attributes of the Animal instance form the index of the DataFrame.
- The values of the attributes are in a single column.

**write_csv():**
- Placeholder method intended for writing the data of the Animal instance to a CSV file.
- Current implementation does nothing in this file.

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