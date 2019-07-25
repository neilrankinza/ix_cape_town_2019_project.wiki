Welcome to the ix_cape_town_2019_project wiki!

Here is where we can work together to document the project and the data.

# Project scope:
1. Build a machine learning model to:
- Predict who is likely to be in work (in survey 1) so that they can intervene at ‘baseline’
- Predict who is likely to work for more than 6 months (this is an extension and is optional)

2. Produce insights which might help the organisation think about interventions

# Deliverables:
A model for each of the sub-questions in part 1 above.
A presentation of a maximum of 10 pages broken down as follows:
- 1 page cover page;
- max 2 pages background including some key parts of what you did;
- max 3 pages on your models;
- max 3 pages on insights;
- 1 page on suggestions for the organisation (which can include insights into things that did not work).
~~An accompanying report in html/word which provides more explanation (not to exceed 10 pages).~~ (no longer required)



Deliverables are due by 8 am (SAST) on the ~~25th~~ 29th July 2019.

# Assessment:
The project will be assessed on:
- Whether you've produced a workable model (even if it is simple)
    + This includes accessible and executable code
- The value of insight for the business
    + This might include suggestions for future work, additions to the survey, operational suggestions, things you've tried and have not worked (so that others don't go down the same dead-ends)
    + Visualisations of the data and insights can be very helpful here
- The process you've followed in the project (including the thought you've put into the analysis and model)

 
# Data:
A longitudinal dataset (for at least some individuals).
There are 83,270 observations in the training data set (which is a csv file in this repo).

Data is collected at a 'baseline' where people are asked about their current circumstances and do some tests.
They are then contacted periodically after that and asked about their labour market status.

## Data collected from tests
There is data from five separate tests (each in a separate csv file). These are:
- CFT: a measure of fluid intelligence (or ability);
- COM: a measure of ability to communicate in English;
- NUM: a measure of numerical ability;
- GRIT: a score for 'grit' or resilience;
- OPT: a measure of a person's optimism. 


## Data collected at 'baseline
- `gender` (male or female, extracted from the SA ID number. People without a South African ID number will most likely be `NA` since the scripts to parse the number will fail).
- `dob` (date of birth, anonimised to the first of the month).
- `province` (where the respondent was living at time of registration).
- `volunteer` (whether the person did any volunteering currently or in the past).
- `leadershiprole` (whether the person has had any leadership role, for example in the church, or on a sports team).
- `peoplelive` (how many people live together in the household, excludes the respondent).
- `peoplelive_15plus` (how many of these people are 15 years or older).
- `numchildren` (number of children the person has).
- `numearnincome` (number of people who earn income in the household).
- `anygrant` (whether the household receives any social grants like the child support grant, disability grant or old age pension. South African households are often multiple generations and so young people can be living with their grandparents who receive a state pension).
- `anyhhincome` (whether the household receives any income).
- `financial_situation_now` (how the person perceives their current financial situation).
- `financial_situation_5years` (what the person thinks their financial situation will be like in 5 years' time).
- `givemoney_yes` (whether they give money to other people, like their family).  

## Data collected from follow-up surveys
People are then contacted periodically (at about 4 monthly intervals) and asked about their current labour market status.

These variables are:
- `survey_date_month` (month and year survey takes place).
- `survey_num` (the number of the survey after the 'baseline' - i.e. `survey_num==1` would be the first survey after baseline).
- `working` (whether a person is working or not at the time of the survey).
- `job_start_date` (when the person started the job).
- `job_leave_date` (the date they left their last job - sometimes it is entered as the current date if they are still working).
- `company_size` (the size of the company someone is working at).
- `monthly_pay` (the monthly pay range if someone is working).
 
## NB
The questions used to collect the data and some of the ranges have changed over time. You might need to 'clean' the data to reflect this.