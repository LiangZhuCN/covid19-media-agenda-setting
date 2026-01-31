# covid19-media-agenda-setting
Dynamic agenda-setting and media responsiveness during COVID-19: A time-series analysis of five mainstream newspapers in China
# COVID-19 Media Agenda-Setting Dataset

This repository provides the dataset used in the article:

**Dynamic agenda-setting and media responsiveness during COVID-19: A time-series analysis of five mainstream newspapers in China**


## Data Description

The dataset contains daily time-series data covering COVID-19 epidemiological indicators and media coverage variables for five major Chinese newspapers during the COVID-19 pandemic.

The data are used to examine dynamic agenda-setting processes and media responsiveness using vector autoregression (VAR), impulse response functions (IRFs), and variance decomposition analysis.

## Files

- **COVID-19 Media Agenda-Setting Dataset.xlsx**  
  Main dataset used for all empirical analyses in the paper.

## Variables (overview)

The dataset includes, but is not limited to, the following variables:

 - **x1**: daily confirmed cases
 - **x2**: daily recovered cases
 - **x3**: daily deaths

- **Y1**: Epidemic (News stories regarding statistical facts and general reports about COVID-19)
- **Y2**: Policies and Ordinances(News stories about government policies, actions, laws, ordinances and regulations)
- **Y3**: Prevention and Control (News stories fighting COVID-19, e.g., prevention and control, diagnosis and treatment, lockdown, detection, vaccines)
- **Y4**: Assistance (News stories about various assistance, e.g., medical/emergency/financial aid, volunteers, people’s help, fundraising, donation, contribution, etc.)
- **DY4**: First-differenced series of Y4  
- **Y5**: Economy and Society	(News stories regarding the impact of COVID-19 on economy and society, e.g., the resumption of work, business activities)
- **Y6**: International Affairs	(News stories reporting international affairs, including foreign affairs, global epidemic, diplomacy, etc.)
- **Y7**: All news stories about COVID-19, i.e., the sum of above six categories.  

Detailed variable definitions and preprocessing steps are described in the Methods section of the paper.

## Data Source and Processing

- Media data were collected from five mainstream newspapers in mainland China.
- Epidemiological data were obtained from officially released COVID-19 statistics.
- All data were preprocessed and aligned on a daily frequency.

## Usage Notes

This dataset is provided for academic research and replication purposes.  
Users are encouraged to cite the associated article when using the data.

## Contact

For questions regarding the dataset, please contact the corresponding author.
