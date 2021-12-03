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


### Example 1 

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

### Example 2

This task looks at the interaction between humor (jokes vs non-jokes) and ambiguity (ambiguous vs unambiguous).  Participants need to make two responses to each audio stimulus.  First, participants need to respond whether the stimulus represents a joke or not.  Second, the participants need to rate how funny they thought the stimulus was.

|onset	| duration	| trial_type	| stim_file	| response_correct	| response_funny	| response_time_correct	| response_time_funny |
|---------------|-------|-------|---------------|-------|-------|---------------|---------|
| 2075.52	| 5.57	| UJ	| 13UJ.ogg	| 0	| 99	| 5046.55	| 5052.91 |
| 27650.8	| 5.113	| AJ	| 36AJ.ogg	| 1	| 99	| 2346.33	| 5094.79 |
| 54616.88	| 5.95	| ANJ	| 33ANJ.ogg	| 0	| 1	| 5049.89	| 2891.23 |
| 77530.01	| 5.836	| UJ	| 21UJ.ogg	| 1	| 2	| 1805.95	| 2711.87 |
| 98150.09	| 6.646	| UNJ	| 14UNJ.ogg	| 1	| 1	| 3651.18	| 2753.99 |


```
{
  "onset": {
    "LongName": "Stimulus Onset",
    "Description": "Time of stimulus onset relative to first volume acquisition (in milliseconds)"
  },
  "duration": {
    "LongName": "Duration of Stimulus",
    "Description": "Duration of stimulus event measured from the onset (in seconds)"
  },
  "trial_type": {
    "LongName": "Audio Clip Type",
    "Description": "Indicates the type of audio file played",
    "Levels": {
      "UJ": "Unambiguous Joke",
      "AJ": "Ambiguous Joke",
      "UNJ": "Unambiguous Non-Joke",
      "ANJ": "Ambiguous Non-Joke"
    }
  },
  "stim_file": {
    "LongName": "Audio Clip Filename",
    "Description": "Audio clip stimulus filenames (in .ogg format)"
  },
  "response_correct": {
    "LongName": "Joke vs. Non-Joke Response Accuracy",
    "Description": "Indicates whether participant's response about whether the audio clip was a joke or not was correct or incorrect",
    "Levels": {
      "0": "Incorrect",
      "1": "Correct"
    }
  },
  "response_funny": {
    "LongName": "Behavioral Rating of Funniness",
    "Description": "Participants rating how funny they thought the audio clip was on a scale from 1 = not funny at all to 9 = extremely funny",
    "Levels": {
      "1": "Not funny at all",
      "2": "Mildly funny",
      "3": "Moderately funny",
      "4": "Extremely funny"
    }
  },
  "response_time_correct": {
    "LongName": "Response Time for Joke vs. Non-Joke Response",
    "Description": "Time for participants to make the joke vs. non-joke response judgement"
  },
  "response_time_funny": {
    "LongName": "Response Time for Funniness Response",
    "Description": "Time for participants to make the funninness rating response"
  }
}
```

## Frequently Asked Questions

1. **What is a .tsv file?** 
TSV stands for “tab-separated values”. A .tsv file stores tab-delimited text in a tabular (i.e., has rows and columns) structure. Basic .tsv files can be created manually in spreadsheet software such as Microsoft Excel. They can also be created in multiple programming languages (e.g., Python, Matlab, R). See the BIDS documentation on Metadata file formats to learn how to read and write .tsv and .json files in Python, Matlab, and R.

2. **What if my events are determined by participant responses?**
Events are often defined by participants’ responses. Therefore, it is important to include additional columns that describe these responses. To keep things consistent between studies, it is a good idea to keep a consistent nomenclature such as “response_xx” (with “xx” representing a unique identifier to describe that type of response). For example, “response_confidence” could be used as a column name for participants’ responses on a confidence rating scale.  

3. **What if I have multiple responses for each stimulus?**
Some tasks involve participants making multiple responses after each stimulus. In this case, you can have two (or more) “response_” columns that describe these responses. Similarly, you might need multiple “response_time_” columns that include the time to make each response. All of these columns should be described in a corresponding .json file. 

 


