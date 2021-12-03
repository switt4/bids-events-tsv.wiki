## Aims and scope

The BIDS events.tsv file is designed to be a single tabular file that contains all relevant information about an experiment that might be needed for first-level analyses.  The BIDS specification regarding [events files](https://bids-specification.readthedocs.io/en/stable/04-modality-specific-files/05-task-events.html) provides a good starting point for researchers, however, details and examples are lacking for a handful of the optional columns.

Required columns, ```onset``` and ```duration```, and optional column, ```response_time```, are self-explanatory, as these are main timing parameters and behavioral parameter, respectively, of nearly every experiment run during functional neuroimaging studies.

The following wiki is meant as an additional resource with more examples, as well as explanations of how we understand the predefined and custom optional columns should be best used.  The wiki currently focuses entirely on fMRI.

## Optional columns defined in the BIDS specification

1. ```sample``` is defined as a number describing the sampling scheme of the recorded modality.  For fMRI, this column could be included to specify the scan number when a stimulus was presented.

2. ```trial_type``` is defined as a string that is the primary categorisation of each trial to identify them as instances of the experimental conditions.  The BIDS specification uses the example of a Go/No-go tasks, where the trial types would be ```go``` and ```no-go```.  For simpler experiments, specifying the ```trial_type``` is straight forward.   

3. ```value``` is defined as either a string or number that is a marker value associated with the event.  The example given is to supply the value of the TTL pulse recorded at the onset of the stimulus.  From the various studies we currently have running, we could not come up with another example use of this column for fMRI experiments.

4. ```HED``` is defined as a Hierarchical Event Descriptor tag.  The HED specification allows users to describe each stimulus using a standardized set of terms. [Appendix III](https://bids-specification.readthedocs.io/en/stable/99-appendices/03-hed.html) offers a number of examples for describing stimuli in terms of the HED specification, including annotating each event directly using this optional ```HED``` column, annotating events using a custom column including event categories, and annotating events by some value contained in an existing column.  For these latter two options, the HED tags are included in the events.json file.

### Example of ```trial_type``` and ```HED``` for a more complex experiment.

## Custom columns

The BIDS specification states that any number of additional columns can be added, provided that descriptions of the columns are included in the events.json sidecar file.  However, no examples are given as to whether column names can be completely customized, or if users should attempt to adopt some uniform naming scheme.

Below are examples of what we think are best practices for including custom columns in an events.tsv for two different tasks.  We also include examples of how the custom columns should be described in the events.json, as well as some brief explanation for our choices.


### Example 1: 

This task presents alcohol and neutral pictures and requires participants to respond with a rating of their current level of craving.

| onset         | duration    | trial_type  | response_time | stim_file        | response_craving |
| ------------- |-------------| ------------|---------------|------------------|------------------|
| 66.51	        | 4358.29     | ETOH        | 20029.68      | Beer9.jpg        | 7                |
| 25585.16	| 4359.25     | ETOH        | 5679.22       | Wine2.jpg        | 6                |
| 37247.17	| 4043.1      | ETOH        | 2859.73       | MultiBeer7.jpg   | 6                |
| 46626.41	| 4334.75     | ETOH        | 1934.64       | MultiLiquor6.jpg | 7                |
| 54234.64	| 4077.43     | NEUTRAL     | 8716.95       | 7003.jpg         | 3                |

```
{
    "trial_type": {
        "LongName": "Stimulus Type",
        "Description": "Indicates the content of the picture displayed",
        "Levels": {
            "ETOH": "Picture containing alcohol or alcohol paraphernalia",
            "NEUTRAL": "Picture containing non-alcohol-related objects",
        }
    }
}

{
    "response_craving": {
        "LongName": "Behavioral Rating of Craving",
        "Description": "Participants rating feelings of craving experienced during each picture on a scale from 1 = no craving to 9 = extreme craving",
        "Levels": {
            "1": "No feelings of craving",
            "2": "Very mild feelings of craving",
            "3": "Mild feelings of craving",
            "4": "Slightly more than mild feelings of craving",
            "5": "Increasingly noticeable feelings of craving",
            "6": "Moderate feelings of craving",
            "7": "Slightly strong feelings of craving",
            "8": "Very strong feelings of craving",
            "9": "Extreme feelings of craving",
        }
    }
}
```





 


