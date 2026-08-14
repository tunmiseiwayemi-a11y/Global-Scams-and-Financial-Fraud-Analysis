<img width="1415" height="782" alt="Financial Scam   Fraud - Dashboard 1" src="https://github.com/user-attachments/assets/480e5888-d7a8-431c-bace-ff060c2befd3" />

Primary Analysis: Financial Fraud Analysis

<img width="762" height="431" alt="Dashboard 2" src="https://github.com/user-attachments/assets/681c6533-06b6-4d25-af8e-01448c9a8956" />

Secondary Analysis: Global Scams and Financial Fraud Analysis

https://drive.google.com/drive/folders/1Ri2RTTk5BxKP5vOzDKA51ch6AJrH2hu_?usp=drive_link

Technical Report

A mixed-scope data analytics project combining a Canadian fraud-reporting dataset with a Nigeria-focused financial scam awareness survey.

Project type: Collaborative data analytics project

Primary technologies documented in the source report: Microsoft Excel / Power Query and Microsoft Power BI
Project period documented in the source: April–May 2026
Project status: Completed within the documented project timeline

1. Project Overview
   
1.1 Executive Summary
   
   <img width="1415" height="782" alt="Financial Scam   Fraud - Dashboard 1" src="https://github.com/user-attachments/assets/24b8c77b-a5b1-486b-8b6c-1bd41179c680" />

Primary Analysis: Financial Fraud Analysis

<img width="762" height="431" alt="Dashboard 2" src="https://github.com/user-attachments/assets/30a24180-20c9-4212-853c-d484eda7695c" />

Secondary Analysis: Global Scams and Financial Fraud Analysis

The Global Scams and Financial Fraud Analysis project analyses financial fraud and scam patterns from two complementary perspectives: a broad fraud-reporting dataset and a Nigeria-specific primary survey. The purpose of combining the sources was to examine fraud volume, financial impact, fraud categories, demographic exposure, geographic reporting patterns, awareness, reporting behaviour, contact channels and prevention preferences.
The secondary dataset was obtained from the Canadian Anti-Fraud Centre (CAFC) Fraud Reporting System through the Government of Canada open-data environment. It covers reported fraud incidents from 2021 to 2025 and supports analysis across fraud categories, complaint volumes, financial losses, countries, victim age groups and reporting behaviour. Because the source is a reporting system and is strongly concentrated in Canada and the United States, the results are interpreted as patterns in reported fraud rather than a complete measure of global fraud prevalence.
The primary dataset was collected through a survey of individuals in Nigeria. The survey captured scam exposure, awareness, confidence in identifying scams, financial loss brackets, reporting behaviour, reasons for non-reporting, information sources, digital safety practices and preferred prevention strategies. The raw survey contained 175 respondent rows. Multi-response fields were normalised in Excel Power Query, resulting in a response-level analytical structure of 54,226 rows and 26 columns.
The project workflow covered planning, data understanding, data cleaning, exploratory analysis, dashboard development, insight generation, reporting and documentation. The secondary analysis produced an interactive Power BI dashboard focused on global fraud patterns; the primary analysis produced a Nigeria-focused dashboard with KPIs and visual analyses of awareness, age, loss, reporting and prevention.
The secondary analysis recorded more than 234,000 complaints and approximately $1.55 billion in financial losses. Investment scams were the dominant financial-loss category, at approximately $938.8 million and about 61% of total losses. Individuals aged 30–49 accounted for the highest number of reported cases, while individuals aged 60–69 recorded the highest financial losses. Reported complaints declined from approximately 68,000 in 2021 to 23,000 in 2025, with March identified as the peak month in the documented analysis.
The Nigeria survey produced a different risk picture. The 25–34 group showed high self-reported awareness but also substantial mid-range losses, while awareness declined sharply with age and was lowest among respondents aged 65+. Public education was the most preferred prevention strategy among experienced victims, and social media was identified as the dominant information channel in the dashboard analysis.
The outputs demonstrate an end-to-end analytics workflow in which raw, inconsistent data was transformed into analysis-ready datasets, analytical views and dashboards. The findings support more targeted fraud-awareness, reporting and prevention strategies while remaining subject to important limitations, particularly reporting bias in the secondary dataset, self-reporting bias in the survey, the survey sample size, and the analytical effects of normalising multi-response fields.

1.2 Project Problem

Financial fraud data is generated at scale, but its usefulness for decision-making depends on whether it can be cleaned, structured, analysed and communicated effectively. The project addressed the difficulty of identifying meaningful patterns in fraud categories, financial losses, demographic exposure, geography, time and local scam-awareness behaviour when source data is fragmented, inconsistently structured or incomplete.
A second problem is interpretive: reported fraud does not necessarily equal actual fraud. Regions with stronger reporting infrastructure may appear more affected simply because more incidents are captured. Similarly, individuals may not report incidents because of embarrassment, fear, perceived lack of benefit or the absence of financial loss. The project therefore treated reporting behaviour and data coverage as part of the analytical context rather than assuming that reported volume directly represents prevalence.

1.3 Objectives

Identify common types of financial scams and fraud patterns.
Analyse fraud trends across regions and periods.
Examine demographic exposure and financial vulnerability.
Identify high-risk patterns and indicators within the available data.
Analyse Nigerian scam exposure, awareness, reporting behaviour and prevention preferences.
Develop interactive dashboards that communicate the findings clearly.
Translate analytical findings into evidence-based observations and recommendations.

1.4 Scope

In scope were data collection and preparation, exploratory analysis, trend and pattern identification, segmentation of fraud types and regions, dashboard creation, visual storytelling, recommendations and technical documentation.
The project did not include development or deployment of a real-time fraud detection system, machine-learning model deployment, or integration with external operational systems. Advanced predictive modelling, additional datasets and expanded primary data collection were identified as possible future directions but were outside the documented project scope.

1.5 Project Type and Status

This was a collaborative data analytics project with multiple workstreams covering data cleaning, analysis, visualisation, observations and recommendations, documentation, project management and quality assurance. The source report identifies the project as completed within its planned timeline, with final deliverables prepared for stakeholders and the sponsor.


2. Problem Context
Financial scams and fraud increasingly operate through digital channels such as online banking, e-commerce, digital payments and social media. The project context recognises fraud categories including phishing, identity theft, investment scams, romance scams and other cyber-enabled financial crimes.
The analytical challenge is not simply to count incidents. A useful fraud analysis needs to distinguish frequency from severity, identify differences between attempted and successful fraud, examine demographic exposure, account for geographic reporting coverage and identify periods or categories where intervention could be prioritised.
The two-source design provides complementary evidence. The CAFC dataset supplies a large historical reporting perspective, while the Nigerian survey provides local behavioural and awareness context that is not directly visible in the secondary reporting dataset.

3. Data Sources and Data Collection
   
3.1 Research Design
This project uses a mixed-data design, combining secondary and primary data to provide both broad and local perspectives on financial fraud. The secondary data support trend analysis across fraud categories, regions, demographics, and time periods, while the primary survey captures direct respondents' experiences in Nigeria. This design deepens the analysis and helps ensure that the findings are not limited to a single geographic context.

3.1.1 Secondary Data
<img width="762" height="431" alt="Dashboard 2" src="https://github.com/user-attachments/assets/674d86a3-cdde-4874-9e61-8a1b37a096ad" />

The secondary dataset was sourced from the Canadian Anti-Fraud Centre Fraud Reporting System and made available through the Government of Canada Open Data Portal. It contains public fraud and identity-crime reports submitted by individuals and subsequently reviewed within the reporting system. The analysis covers reported incidents from 2021 through 2025.
The dataset is tabular, with rows representing individual fraud/scam reports and columns capturing attributes such as country, age group, gender, complaint type, fraud category, financial loss, reporting status, solicitation method and other case characteristics.

3.1.2 Primary Data

<img width="1415" height="782" alt="Financial Scam   Fraud - Dashboard 1" src="https://github.com/user-attachments/assets/d3b0dbd4-9454-4b48-a1e6-5d286a71786d" />

The primary dataset came from a survey of individuals in Nigeria who had experienced or been exposed to financial scam attempts. The raw dataset contained 175 respondent rows. The survey instrument captured demographics, scam exposure, contact channels, suspicious-message frequency, financial loss, reporting, awareness, confidence, information sources, digital safety practices, perceived vulnerability and preferred prevention strategies.
The survey included multiple-response questions. These responses were initially stored as comma-separated options within individual cells. The data-preparation process therefore reshaped selected multi-response columns into response-level records so that each selected option could be counted independently.

3.1.3 Analytical Variables

Area
Key variables documented in the report
Fraud case identification
Number_ID
Time
Date_Received
Complaint/reporting
Complaint_Received_Type, Complaint_Type, Reporting_Channel, Outcome
Geography
Country, State
Fraud classification
Fraud And CyberCrime Thematic Categories, Fraud_Type
Contact/solicitation
Solicitation_Method
Financial impact
Amount_Lost, Financial Loss
Demographics
Victim_Age_Range, Victim_Gender, Employment Status, Highest Level of Education
Awareness and confidence
Awareness Rating, Confidence in Identifying Scams
Prevention behaviour
Safety Practices, Strategies to Reduce Financial Scams
Information exposure
Source of Information on Scams
Victimisation history
Experienced a financial scam or fraud attempt, No of Times Scammed
Reporting
Institution Reported to, Reporting_Channel
Primary survey geography
Country, State


4. Data Preparation and Cleaning
   
Overview of Data Preparation Approach
Data preprocessing is a critical stage in ensuring the reliability and accuracy of analytical outputs. Given the dataset's inconsistencies and incomplete entries, a structured Extract, Transform, Load (ETL) process was implemented to convert the raw data into a “gold standard” dataset suitable for analysis.
The preprocessing approach was guided by the need to:
Ensure consistency across categorical variables
Remove low-quality or non-informative entries
Preserve data integrity while maintaining sufficient sample size
Standardise formatting for accurate aggregation and reporting

4.1 Secondary Dataset Preparation

The secondary dataset was processed using an ETL-oriented workflow. The objective was to produce a consistent analytical dataset while preserving sufficient sample size and avoiding misleading aggregation caused by inconsistent categorical values.

<img width="762" height="431" alt="Dashboard 2" src="https://github.com/user-attachments/assets/8a291857-54a6-417c-af60-6d0e6b87b846" />

4.1.1 Missing Values
Records with critical missing fields were removed where the missing information would undermine the analysis.
Entries labelled “Unknown” were excluded where they introduced ambiguity.
“Not Available” entries were selectively retained to avoid excessive data loss.
Records with undefined geographic information were removed.
Inconsistent age-group entries were excluded to maintain demographic reliability.
Frequency distributions and summary statistics were used after cleaning to check consistency and identify residual anomalies.

4.1.2 Duplicate Removal
Duplicate records were identified and removed using unique identifiers across the attributes. This was intended to ensure that each retained record represented a single fraud occurrence and to prevent duplicate records from inflating complaint and loss metrics.

4.1.3 Standardisation
TRIM was applied to remove leading and trailing spaces from text fields.
PROPER was used to standardise capitalisation in categorical variables.
Inconsistent and non-standard entries were removed where appropriate.
Non-informative categories were excluded.
Low-relevance fields with excessive missingness, including province-level information, were removed.
Categorical and text fields were structured for consistent aggregation, pivot-based analysis and visualisation.

4.2 Primary Survey Preparation

The survey dataset was cleaned and transformed in Microsoft Excel using Power Query. The process was designed to improve consistency, traceability and analytical usability, particularly because several questions permitted multiple selections and the source contained inconsistent free-text responses.

4.2.1 Unique Identifier

An index column beginning at 1 was added to provide a unique respondent identifier and maintain traceability after reshaping.

4.2.2 Multi-response Normalisation

The Split Column by Delimiter function was used with a comma delimiter, and selected multi-response answers were split into rows rather than columns. The affected fields included Scam Type, Contact Type, Institution Reported To, Reason for Not Reporting, Source of Information on Scams, Safety Practices and Strategies to Reduce Financial Scams.
This transformation changed the dataset from 175 respondent rows to 54,226 response-level rows. The purpose was not to imply that the survey had 54,226 respondents; rather, the expanded row count reflects multiple selected responses being represented as individual analytical records.

4.2.3 Text and Location Standardisation

Relevant text fields were trimmed to remove leading, trailing and irregular spacing.
The timestamp was split into date and time, after which the time component was removed because it was not required for analysis.
Country/Region was split into Country and State using a hyphen delimiter.
Where only a Nigerian state was supplied, the country was standardised to Nigeria.
Country variants such as “Nigeria,”, “Nigeria.”, “Nigerian” and “Nigerian_” were unified as Nigeria.
State names were standardised for spelling, capitalisation and formatting, including variants such as “lagos”, “Lagos state”, “Lagos State.” and “LagosState”.

4.2.4 Missing and Null Values

Empty and null values were replaced with “N/A”. Variants including Nil, Nill, Na, N/At all and N/Athing were standardised to the same category to prevent category fragmentation during aggregation.

4.2.5 Final Primary Dataset Structure

Measure
Documented value
Rows
54,226 normalised response-level records
Columns
26
Original respondent rows
175
Core retained variables
Age group, awareness level, financial-loss bracket, reporting status, prevention preferences and awareness channels


5. Analytical Methodology
   
5.1 Overall Analytical Workflow

Define the analytical problem and questions.
Understand the structure and limitations of the two datasets.
Clean, standardise and validate the source data.
Reshape multi-response survey fields for response-level analysis.
Conduct exploratory analysis and identify initial patterns.
Examine relationships across fraud type, geography, demographics, financial impact and time.
Develop Power BI dashboards and supporting visualisations.
Interpret results in the context of reporting bias, survey limitations and data structure.
Translate findings into observations, implications and recommendations.
5.2 Secondary Data Analysis
The secondary analysis used aggregation, segmentation and trend analysis. Pivot-table and structured-query approaches were used to examine fraud categories, financial losses, country distribution, demographic exposure, complaint type and temporal patterns. Power BI was then used to communicate these analytical dimensions through an interactive dashboard.

5.3 Pre-analysis Questions

How does age relate to financial loss?
How does fraud type vary by country or region?
How does complaint volume vary by month and year?
Which fraud categories generate the greatest financial losses?
Which demographic groups experience the highest reported exposure versus the highest financial impact?

5.4 Primary Survey Analysis

The primary analysis used frequency counts, subgroup or highlight analysis, and comparative percentages. The documented highlight approach examined counts within selected categories, such as the number of respondents in a particular age group among those reporting losses above a specified threshold. Comparative percentages were used to show escalation between baseline and subsequent loss groups.

5.5 Awareness and Loss Metrics

Metric
Documented scale/definition
Awareness
0 = Not at all aware; 1 = Slightly aware; 2 = Somewhat aware; 3 = Moderately aware; 4 = Very aware; 5 = Extremely aware
Loss brackets
<₦50,000; ₦50,000–₦200,000; ₦200,001–₦500,000; >₦500,000
Prevention strategy categories
Public education, bank security, stronger laws, technology warnings
Visual formats
KPI cards, horizontal bars, funnel, stacked columns, pie charts and trend lines


5.6 Analytical Assumptions

Survey responses were assumed to be honest and accurate.
Normalisation of multi-response fields was assumed to preserve response independence for category-level analysis.
Replacing missing or equivalent null expressions with N/A was assumed not to materially bias frequency counts.

6. Analysis and Results

6.1 Secondary Dataset: Overall Fraud Landscape
The analysis identified more than 234,000 reported complaints between 2021 and 2025 and approximately $1.55 billion in financial losses. The documented average loss per complaint was approximately $7,000. These figures establish both high reporting volume and substantial financial impact.
KPI
Documented result
Reported complaints
234,000+
Total financial loss
Approximately $1.55 billion
Average loss per complaint
Approximately $7,000
Highest reported country in the dashboard
Canada
Peak complaint month
March


6.2 Fraud Type and Financial Impact

Investment-related scams were the dominant financial-loss category. The analysis recorded approximately $938.8 million in investment-scam losses, compared with approximately $59.5 million for service scams and $22.2 million for merchandise scams. Investment scams also had the highest average loss per case at approximately $70,000.
Investment scams represented approximately 61% of total losses in the documented analysis. This concentration means that frequency alone would not adequately describe fraud risk: a category with fewer incidents can create substantially greater economic damage if the loss per incident is high.
6.3 Victimisation versus Attempts
The complaint-type analysis indicated that approximately 70% of reports were classified as confirmed victim cases, with a substantial remainder representing attempted scams. Victimisation rates varied by scam type: investment scams were reported at 93%, merchandise scams at 85%, and service scams at 76%. Bank investigator scams were notable because attempted cases, at 56%, exceeded successful cases in the documented analysis.
The presence of attempted scams was treated as an opportunity for proactive prevention because intercepted attempts can provide early signals before financial loss occurs.

6.4 Geographic Distribution

Canada recorded a strong concentration of reported fraud and financial losses and the highest average loss per complaint in the dashboard analysis. However, the source data is heavily concentrated in Canada and the United States, while Africa, Asia and South America are comparatively underrepresented. The geographic result therefore cannot be interpreted as proof that Canada has the highest underlying fraud prevalence globally.

6.5 Demographic Exposure and Financial Vulnerability

A key finding was the difference between exposure frequency and financial severity. Individuals aged 30–49 recorded the highest number of reported fraud cases, while individuals aged 60–69 recorded the highest financial losses despite fewer reported cases.
The resulting interpretation is a dual-risk pattern: working-age individuals appear more exposed by case frequency, while older individuals appear more financially vulnerable per incident. This distinction supports segment-specific rather than one-size-fits-all prevention strategies.

6.6 Temporal Trends

Reported complaint volumes declined from approximately 68,000 cases in 2021 to approximately 23,000 in 2025. The report explicitly cautions that this decline does not necessarily mean fraud itself declined. Possible explanations identified in the analysis include underreporting and movement toward less visible fraud channels.
March was identified as the peak month for overall complaint activity. The source analysis suggested a possible association with increased financial activity around tax and reporting periods; this is presented as an interpretation rather than a tested causal relationship.

6.7 Scam-type Seasonal Patterns

Scam type
Documented peak month
Investment scams
January
Service scams
March
Merchandise scams
July
Bank investigator scams
August


The documented seasonal pattern suggests that fraud activity may vary by scam category and time of year. These patterns can inform monitoring and awareness timing, although the source report does not establish causality.
6.8 Non-financial Fraud Categories
Personal information theft, phishing, modem hijacking, identity fraud and fraudulent checks were not associated with direct financial losses in the dataset. The report correctly distinguishes absence of recorded direct loss from absence of risk: such incidents can represent data compromise or an early stage preceding more consequential fraud.

6.9 Secondary Dashboard Interpretation

The dashboard consolidated multiple dimensions into an interactive interface. Its KPI layer established the overall scale and severity of reported fraud, while the supporting visuals enabled comparison by fraud type, geography, age group, complaint type and time.
Fraud Type Distribution: The visualisation of financial losses by scam type clearly shows that investment scams dominate total financial losses, significantly outweighing all other categories.

This chart highlights the concentration of financial risk within a single fraud category and reinforces the need for targeted intervention strategies.
Geographic Distribution: The geographic visualisation illustrates the distribution of fraud reports across countries, with a notable concentration in Canada.

While this suggests a higher incidence of reported fraud in this region, it also reflects the influence of data availability and reporting systems, which should be considered when interpreting the results.
Demographic Analysis: Two key visualisations provide insight into demographic patterns:

Complaints by Age Group shows that individuals aged 30–49 report the highest number of fraud cases.

Financial Loss by Age Group indicates that individuals aged 60–69 incur the highest financial losses

Together, these visuals highlight the distinction between frequency of exposure and severity of impact, which is critical for targeted fraud prevention.
Complaint Type Distribution: The distribution of reports by complaint type shows that the majority are confirmed victim cases, while a significant portion involves attempted fraud.

This visualisation emphasises the presence of early-stage fraud detection and the opportunity to strengthen preventive measures.
Temporal Trends: The time-series visualisation highlights trends in fraud reporting, showing a decline in complaint volumes from 2021 to 2025.

Despite this decline, the persistence of high financial losses suggests that fraud may be evolving toward higher-value incidents or reduced reporting visibility.
Interpretation and Analytical Value: The visualisations collectively provide a multidimensional view of fraud patterns, enabling:
Identification of high-risk fraud categories
Understanding of demographic vulnerabilities
Recognition of geographic reporting biases
Detection of temporal trends and anomalies
By combining these perspectives, the dashboard serves as a critical tool for analysis and decision-making, supporting the development of targeted fraud-prevention strategies.

6.10 Primary Survey: Risk and Awareness Analysis

The Nigerian survey analysis examined competing hypotheses about vulnerability, including the possibility that vulnerability is broadly distributed and the expectation that older respondents would experience the greatest financial losses. The documented results challenged a simple age-based assumption.

6.10.1 Age 25–34 and the Awareness/Loss Paradox

For the documented n=25 analysis of the 25–34 group, awareness was distributed as Moderate (4), Very (14) and Extremely (7). The loss-escalation analysis recorded 17 people in the <₦50,000 group, 4 in the ₦50,000–₦200,000 group, 6 in the ₦200,001–₦500,000 group and 1 in the highest loss group.
The source report describes the ₦200,001–₦500,000 bracket as a 600% escalation relative to the previous group. This was interpreted as an awareness paradox: high self-reported awareness did not eliminate exposure to meaningful financial loss.

6.10.2 Non-reporting and Silence

Among the documented non-reporting analysis, “No financial loss” and “Reporting won't help” were prominent reasons. Embarrassment/fear was also identified as a specific reporting barrier. For respondents who did not report because of embarrassment/fear, the documented loss distribution included one individual in each of the ₦50,000–₦200,000, ₦200,001–₦500,000 and >₦500,000 categories.
The analysis also found that these silent victims favoured institutional interventions such as bank security, stronger laws and technology warnings rather than public education.
6.10.3 Information Channels and Prevention Preferences
Public education was the strongest documented prevention preference, with 110 responses compared with 10 for bank security. Social media was identified as the leading awareness channel across the higher awareness levels. Among very aware respondents, social media had an index of 21 with 9 highlights, while news/media had an index of 32 with 5 highlights. Among extremely aware respondents, social media had an index of 18 with 2 highlights and news/media an index of 19 with 4 highlights.
6.10.4 Awareness by Age
The analysis identified the highest levels of self-reported awareness at ages 25–34, followed by a sharp decline from 35–44 to 45–54. The 65+ group showed the lowest awareness levels, including levels 0–1. The report characterises the relationship beyond age 34 as a strong negative correlation between age and scam awareness.
6.10.5 Financial Loss Distribution
Loss bracket
Documented index/victim count
Interpretation in source report
<₦50,000
17
Highest frequency; high-volume, low-value
₦50,000–₦200,000
15
Substantial middle group
₦200,001–₦500,000
13
Part of a combined 28 victims across mid-range brackets
>₦500,000
11
Lowest frequency


The documented pattern shows an inverse relationship between loss amount and victim count: as the loss bracket increases, the number of victims decreases. However, the two mid-range brackets combined represented 28 victims, exceeding the 17 victims in the lowest bracket.
6.10.6 Primary Dashboard

KPI cards covering key safety practice (2FA), top information source, leading scam contact channel (phone calls), and most exposed state.
Horizontal bar chart for age-group risk comparison.

Awareness trend chart showing the decline in awareness with age.

Funnel chart for financial-loss distribution.

Stacked column chart for reasons for non-reporting.

Pie chart for prevention-strategy preferences.

Awareness-channel chart showing social media prominence.

7. Key Findings, Insights and Implications
   
7.1 Findings Directly Supported by the Analysis

Reported fraud volume exceeded 234,000 cases across the 2021–2025 secondary dataset, with approximately $1.55 billion in recorded losses.
Investment scams were the largest financial-loss category at approximately $938.8 million and approximately 61% of total losses.
The 30–49 age group had the highest reported case volume, while the 60–69 group had the highest financial losses.
Reported complaints declined substantially from approximately 68,000 in 2021 to 23,000 in 2025.
March was the peak month for overall complaint volume in the documented analysis.
The Nigerian survey showed high awareness among 25–34 respondents alongside substantial mid-range losses.
Awareness declined sharply with age, with the lowest documented levels among respondents aged 65+.
Social media was a major source of scam-awareness information, while public education was the most preferred prevention strategy among experienced victims.
Embarrassment/fear and the belief that reporting would not help were documented barriers to reporting.

7.2 Interpretation
The most important analytical distinction is between exposure, frequency and severity. A group can appear frequently in reported cases without suffering the largest financial losses. Likewise, a decline in reported incidents may coexist with high financial losses if reporting changes or if fraud shifts toward less visible channels.
The primary survey further demonstrates that awareness should not be treated as synonymous with protection. The 25–34 group reported high awareness but also substantial losses, indicating that awareness campaigns alone may not be sufficient without behavioural, technological and institutional safeguards.

7.3 Implications

Fraud-prevention resources should prioritise high-loss categories such as investment scams.
Prevention strategies should distinguish between groups with high exposure and groups with high financial vulnerability.
Attempted fraud should be treated as a useful early-warning signal rather than ignored because no loss occurred.
Reporting systems need to address accessibility, confidence and perceived usefulness to reduce underreporting.
Awareness programmes should use channels that reach the intended demographic groups, with particular attention to older populations.
Geographic comparisons should incorporate reporting coverage and infrastructure before being interpreted as prevalence estimates.

8. Recommendations
   
8.1 Target High-impact Fraud Categories

Prioritise investment-scam monitoring, awareness and regulatory attention because the category accounts for a disproportionate share of recorded financial losses. The source report recommends stronger monitoring of suspicious platforms and stricter controls around high-risk transactions.

8.2 Use Seasonal Risk Signals

Use the documented monthly patterns to strengthen monitoring and awareness during higher-risk periods, including category-specific peaks. The project specifically recommends increased monitoring and enforcement during identified peak periods.

8.3 Strengthen Early-warning Controls

The high presence of attempted scams indicates an opportunity to use pre-loss signals. Financial institutions and platforms can use unusual activity patterns, alerts and intervention mechanisms to interrupt suspicious transactions before completion.

8.4 Segment Prevention by Demographic Risk

Awareness campaigns should address the higher exposure observed among 30–49-year-olds, while stronger safeguards and financial-protection measures should address the higher financial vulnerability observed among 60–69-year-olds. The Nigerian survey also indicates a need to improve awareness among older adults, especially the 65+ group.

8.5 Improve Reporting Systems

The project recommends simplifying reporting channels, considering anonymous reporting options and integrating reporting mechanisms with mobile and banking platforms. This directly addresses the documented barriers of embarrassment/fear, perceived lack of usefulness and limited reporting visibility.

8.6 Treat Non-financial Fraud as an Early Risk Signal

Incidents such as phishing, identity fraud and personal-information theft should not be dismissed because direct monetary loss is not recorded. They can represent data-compromise events or precursors to subsequent financial fraud. Data-protection education and monitoring of identity-related signals are therefore recommended.

8.7 Strengthen Public Education

Public education was the strongest prevention preference in the Nigerian survey. Social media was also identified as an important awareness channel. Future interventions could therefore test different social-media content formats, as suggested in the source report.

9. Technical Implementation

   
9.1 Microsoft Excel and Power Query
   
Microsoft Excel was used for data preparation, transformation and preprocessing. Power Query was used particularly for the primary survey to create respondent identifiers, split multi-response fields, standardise text and location fields, handle null values and produce an analysis-ready structure.

9.2 Microsoft Power BI

Power BI was used for dashboard development and visualisation. The documented visual layer included KPI cards, horizontal bar charts, funnel charts, stacked column charts, pie charts and trend lines. The dashboards provided interactive views across fraud category, geography, age, financial loss, reporting behaviour and awareness.

9.3 Analytical Techniques

Descriptive aggregation and frequency analysis.
Segmentation by fraud category, geography and demographic group.
Time-series analysis of reported complaint volumes.
Comparison of financial loss across fraud types and age groups.
Attempted-versus-victimised complaint analysis.
Subgroup/highlight analysis within the Nigerian survey.
Comparative percentage calculations for loss escalation.
Dashboard-based visual exploration and analytical storytelling.
No SQL queries, Python/Pandas workflows, statistical tests, machine-learning models or predictive models are documented in the source report. These technologies have therefore not been added to the portfolio report as completed project components.

10. Project Outputs and Deliverables
    
Cleaned secondary fraud dataset.
Raw and cleaned primary/secondary data assets documented in the report.
Pre-analysis board.
In-analysis board.
Chart sheets.
Interactive Power BI dashboards.
Observations board.
Recommendations board.
Technical documentation.
Data dictionary.
Risk register.
Project charter and work breakdown structure.
Recorded project meetings/meeting links as listed in the original deliverables.
Final presentation and supporting project documentation.

10.1 Source Data Assets Documented

Asset
Documented name/location
Secondary raw data
https://drive.google.com/drive/folders/1Ri2RTTk5BxKP5vOzDKA51ch6AJrH2hu_?usp=sharing
Secondary cleaned data
https://drive.google.com/drive/folders/1Ri2RTTk5BxKP5vOzDKA51ch6AJrH2hu_?usp=sharing
Secondary analysis folder
https://drive.google.com/drive/folders/1Ri2RTTk5BxKP5vOzDKA51ch6AJrH2hu_?usp=sharing
Primary analysis folder
https://drive.google.com/drive/folders/1Ri2RTTk5BxKP5vOzDKA51ch6AJrH2hu_?usp=sharing
Survey response asset
https://drive.google.com/drive/folders/1Ri2RTTk5BxKP5vOzDKA51ch6AJrH2hu_?usp=sharing


11. Individual Contribution and Team Structure
    
The project was collaborative, and my documented individual contribution covered two specific analytical workstreams. For the secondary fraud dataset, I contributed to dashboard visualisation, helping translate the team's analysis into visual reporting within the Power BI dashboard. For the primary Nigerian financial scam survey, I contributed to the development of observations and recommendations, interpreting the analysed patterns and translating them into practical implications. These contributions formed part of a wider team workflow covering data preparation, analysis, visualisation, documentation, project management and quality assurance. I have not attributed the other workstreams to myself where the source report does not establish that I personally performed them.
Because the source report does not assign specific completed tasks to each individual analyst beyond the role title, this portfolio version does not attribute specific cleaning, dashboard, analysis or documentation tasks to the individual contributor without additional confirmation. The overall project outputs are therefore presented as team outputs, while the individual role is recorded as Data Analyst.
Team role
Documented responsibility
Project Manager
Execution, coordination and delivery
Data Cleaning Lead
Dataset preparation and validation
Analysis Lead
Analysis and insight generation
Visualisation Lead
Dashboards and reports
Documentation Lead
Project documentation
QA Lead
Quality and consistency checks
Support roles
Progress tracking, tools management and risk management


Named project team members documented in the source include Isabella Ojeah (Project Manager); Oluwatunmise Esther Iwayemi, Odinakachi Nnuforole, Damilola Ogundiran, Uchechukwu Esomchi, Kate Ihuoma Ahukanna, Ezinne Okalanwa, Firdaous Wurola Olaoniye and Godswill Opute (Data Analysts).

12. Challenges and Limitations
    
12.1 Data Quality

Both datasets contained missing values, duplicates, inconsistent formatting, unstandardised categories, incomplete demographic information and structural differences. These issues increased the time required for validation and preparation.

12.2 Reporting Bias

The secondary dataset represents reported incidents rather than all incidents. Canada and the United States are heavily represented, while Africa, Asia and South America are underrepresented. Geographic rankings therefore reflect reporting coverage as well as fraud patterns.

12.3 Survey Limitations

The primary survey sample consisted of 175 respondents before multi-response normalisation.
Self-reported financial losses may be understated or rounded.
Awareness was self-rated rather than objectively tested.
The survey recruitment method is not documented sufficiently to establish representativeness.
Digitally excluded populations may be underrepresented.
Recall bias may affect respondent reporting.
Normalising multi-response fields can increase category frequencies and should not be interpreted as an increase in respondent count.

12.4 Analytical Validity

The source report notes that the highlight analysis was not statistically adjusted for multiple comparisons. The analysis is therefore best understood as descriptive and exploratory rather than as evidence of causal relationships.

12.5 Project Constraints

Fixed project timeline.
Limited resources.
Dependence on available datasets and tools.
Potential team-member availability issues.
Communication and coordination requirements across multiple workstreams.
Scope constraints that prevented predictive modelling, machine learning and system deployment.
14. Risk Management
ID
Risk
Likelihood
Impact
Score
Rating
Mitigation
Status
R001
Poor data quality and inconsistent records
5
5
25
High
Cleaning, validation and standardisation
Managed
R002
Missing/incomplete survey responses
4
4
16
High
Validate and replace missing values where appropriate
Managed
R003
Timeline delays
5
4
20
High
Prioritise tasks and conduct progress reviews
Managed
R005
Communication gaps
4
4
16
High
Regular meetings and shared communication channels
Managed
R006
Limited survey sample size
3
5
15
High
State limitations and scope clearly
Accepted
R007
Team member unavailability
3
4
12
Medium
Redistribute tasks and monitor workload
Managed
R008
Self-reported response bias
3
3
9
Medium
Acknowledge limitations and validate patterns where possible
Accepted
R009
Tight review/feedback cycles
4
3
12
Medium
Set internal deadlines
Managed
R011
Network problems
3
4
12
Medium
Document transformation process clearly
Managed
R012
Inaccurate geographic data
2
4
8
Medium
Location standardisation and consistency checks
Managed


Risk score was defined as Likelihood × Impact. The documented rating ranges were 1–5 Low, 6–12 Medium and 13–25 High. Likelihood and impact were scored from 1 (very low/minimal) to 5 (very high/critical).

13. Project Delivery Framework
    
13.1 Timeline

Phase
Documented dates
Core activities
Initiation & Planning
16–20 Apr 2026
Team alignment, roles, charter, tools and communication
Data Understanding
21–23 Apr 2026
Dataset structure, key questions and hypotheses
Cleaning & Preparation
24–26 Apr 2026
Missing values, duplicates, standardisation, clean dataset
Data Analysis
27 Apr–1 May 2026
EDA, patterns, trends, segmentation
Visualisation & Insights
2–3 May 2026
Dashboards, visual storytelling, insights
Reporting & Presentation
4–5 May 2026
Insights, executive summary, review
Final Review & Submission
6–8 May 2026
QA, presentation and deliverables
Closing
8–13 May 2026
Finalisation, review, feedback and retrospective


13.2 Work Breakdown Structure

Initiation: define objectives, stakeholders and scope; form the team; establish communication; conduct kickoff.
Planning: develop timeline, WBS, milestones, resource plan, data requirements, risk register and documentation standards.
Execution: acquire and understand data; clean and validate datasets; define analytical questions; analyse, segment and identify trends; define KPIs; build dashboards; generate observations, insights and recommendations; document methods.
Monitoring: track tasks and milestones; perform QA; monitor risks; conduct team coordination and resolve blockers.
Closing: prepare final presentation and executive summary; finalise dashboards; conduct QA and incorporate feedback; submit deliverables; gather feedback and conduct retrospective.

14. Data Dictionary
    
The source report documents the following key fields for the analytical dataset. The descriptions below preserve the documented definitions and examples.
Column
Type
Description / Example
Number_ID
Text/String
Unique identifier for each fraud case; example 350308; duplicates not allowed
Date_Received
Date
Date the fraud incident occurred; documented format MM-DD-YYYY
Complaint_Received_Type
Text/String
Medium through which the complaint was submitted; example Phone
Country
Text/String
Country where the fraud occurred; example Canada
Fraud And CyberCrime Thematic Categories
Text/String
Structured classification of fraud/cybercrime incidents; example Investment
Fraud_Type
Text/String
Type of fraud or scam; example Phishing
Solicitation_Method
Text/String
Medium used, such as Email, Phone or Online
Amount_Lost
Numeric/Currency
Financial loss incurred; example $50,000.00
Awareness Rating
Text/String
Individual rating on scam awareness; example 4 – very aware
Confidence in Identifying Scams
Text/String
Respondent confidence level
Source of Information on Scams
Text/String
Means of obtaining scam information; example Social Media
Safety Practices
Text/String
Steps used to prevent/protect against scams; example 2FA
Most Vulnerable Group
Text/String
Perceived group more prone to scams
Are Governments and Financial Institutions doing enough?
Text/String
Perceived government/financial-institution prevention effort
Strategies to Reduce Financial Scams
Text/String
Ways to inform/alert people; example Increased Media Coverage
Currency
Text/String
Currency of transaction; required if multi-currency
Employment Status
Text/String
Current employment status
Experienced a financial scam or fraud attempt
Text/String
Whether respondent experienced fraud; Yes/No
Financial Loss
Text/String
Whether the fraud resulted in monetary loss; Yes/No
Frequency of Scam Messages
Text/String
Frequency of fraudulent messages
Institution Reported to
Text/String
Agency/institution to which fraud was reported
Highest Level of Education
Text/String
Education level
Victim_Age_Range
Numeric
Age range; example 45–54
Victim_Gender
Text/String
Gender; documented standard values M/F/Other
Language_Of_Correspondence
Text/Categorical
Language used in fraud communication/reporting; example English
Complaint_Type
Text/Categorical
Whether incident was attempted or resulted in victimisation
Number Of Victims
Numeric/Integer
Number of individuals affected/victimised
No of Times Scammed
Numeric/Integer
Number of times respondent experienced fraud
Outcome
Text/String
Case status; example Pending/Resolved
Reporting_Channel
Text/String
How fraud was reported; example Bank
State
Text/String
State where respondent resides; example Abuja


15. Project Status and Future Development

The source report documents the project as completed within the planned delivery cycle. The completed analytical scope included data preparation, descriptive/exploratory analysis, dashboard development, observations, recommendations and documentation.
Future development identified in the source includes collecting objective, test-based awareness scores; expanding the survey to digitally excluded populations, including rural and very elderly respondents; A/B testing social-media awareness formats such as video, text and infographics; and piloting/evaluating a cooling-off-period intervention with a bank.
The source also identifies advanced analysis, predictive modelling, machine learning and additional datasets as possible areas for future expansion, but these were not part of the completed scope and are not represented as completed project capabilities.

16. Conclusion
    
The Global Scams and Financial Fraud Analysis project demonstrates an end-to-end data analytics workflow applied to a complex, real-world problem. By combining a large secondary fraud-reporting dataset with a Nigeria-focused survey, the project examined fraud from both a reporting-scale and behavioural-awareness perspective.
The analysis established a substantial reported financial burden, with more than 234,000 complaints and approximately $1.55 billion in recorded losses in the secondary dataset. It also showed why fraud risk should not be assessed through volume alone: investment scams generated a disproportionate share of financial losses, while demographic analysis revealed different patterns of exposure and financial vulnerability.
The Nigerian survey added a local behavioural dimension. High awareness among younger respondents did not eliminate financial losses, awareness declined with age, and reporting barriers and prevention preferences revealed areas where institutional and communication interventions could be strengthened.
Technically, the project required substantial data preparation, including missing-value treatment, duplicate handling, text and categorical standardisation, geographic cleaning and multi-response normalisation. The resulting analytical datasets supported Power BI dashboards that translated the findings into accessible visual outputs.
The principal limitation is that neither source provides a complete measure of actual fraud prevalence. The secondary data reflects reporting coverage and the primary data reflects a limited self-reported Nigerian sample. The findings should therefore be used as evidence of observed patterns within the available data rather than as definitive estimates of global or national fraud prevalence.
Overall, the project shows how structured data preparation, exploratory analysis, segmentation and dashboard storytelling can convert fragmented fraud data into evidence that can inform awareness, monitoring, reporting and prevention decisions.


17. References and Source Materials
    
The following references are reproduced from the source technical report.
Canadian Anti-Fraud Centre (2024). Canadian Anti-Fraud Centre Dataset. https://www.antifraudcentre-centreantifraude.ca/index-eng.htm
Government of Canada (2024). Government of Canada Open Data Portal. https://open.canada.ca/en/open-data
Microsoft (2024). Power Query documentation: Microsoft Excel Power Query transformations. https://learn.microsoft.com/en-us/power-query/
Microsoft (2024). Power BI Dashboard Documentation. https://learn.microsoft.com/en-us/power-bi/
Survey instrument and raw data (2026). Internal Team Archive, Global Scams and Financial Fraud Analysis Project.


Appendix A. Survey Instrument

The survey instrument documented in the source report is retained here as technical evidence of the primary-data collection design.

Section 1 – Demographics

Age Group: Under 18; 18–24; 25–34; 35–44; 45–54; 55–64; 65 and above.
Gender: Male; Female; Prefer not to say.
Country / Region of Residence.
Highest Level of Education: Secondary school or less; College/Diploma; Undergraduate degree; Postgraduate degree.
Employment Status: Student; Employed; Self-employed; Unemployed; Retired.

Section 2 – Exposure to Financial Scams

Whether the respondent had ever been targeted by a financial scam or fraud attempt.
Scam type(s): phishing, phone call scams, online shopping fraud, investment scams, cryptocurrency scams, romance scams, job/employment scams, identity theft, immigration/visa scam and other.
Contact method(s): email, phone call, SMS/WhatsApp, social media, websites/online ads and other.
Frequency of suspicious messages/calls: never, rarely, occasionally, frequently, very frequently.

Section 3 – Impact and Reporting

Whether the scam resulted in financial loss.
Approximate loss: <₦50,000; ₦50,000–₦200,000; ₦200,001–₦500,000; >₦500,000; Prefer not to say.
Number of times scammed: 1, 2, 3, 4, 5 or more.
Whether the scam was reported.
Reporting destinations: bank/financial institution, police, EFCC/law enforcement, national fraud platform, online platform or other.
Reasons for non-reporting: did not know where to report; thought reporting would not help; embarrassment/fear; no financial loss; other.

Section 4 – Awareness and Risk Indicators

Awareness rating from 0 (not at all aware) to 5 (extremely aware).
Confidence in ability to identify a financial scam.
Sources of information: news/media, social media, bank alerts, friends/family, workplace/school, government/official websites.
Digital safety practices: strong unique passwords, 2FA, antivirus/security software, avoiding suspicious links, regular bank-statement checks.

Section 5 – Prevention and Opinions

Perceived most vulnerable group: elderly, young adults, students, low-income earners or everyone equally vulnerable.
Whether governments and financial institutions are doing enough: Yes, No, Not sure.
Preferred strategies: better public education, stronger laws/penalties, improved bank security, technology-based warnings/alerts, increased media coverage.
Open-ended experiences or suggestions.


Appendix B. Information Requiring Confirmation Before Publication

The individual contribution has now been confirmed: dashboard visualisation for the secondary dataset, and observations and recommendations for the primary Nigerian survey dataset.
The source uses both “global” and “broader/CAFC” framing, although the secondary dataset is geographically concentrated in Canada and the United States. The report retains the original project title but explicitly qualifies geographic interpretation.
The source report refers to “structured queries” and “pivot tables” but does not provide actual SQL query text. No SQL code should be claimed unless supporting files are supplied.
The source report does not document Python, Pandas, Tableau or other analytics technologies. They have intentionally not been added to the completed technical workflow.
The phrase “strong negative correlation” is documented for age and awareness, but no correlation coefficient or statistical test result is supplied. If this is retained in a final portfolio, the underlying calculation should be supplied if available.
The survey-analysis section contains “index” and “highlight” measures without a complete technical definition or formula. The report preserves the terminology but does not invent a statistical interpretation.
The source states that Canada is the top affected country, but this should be presented as the top reported country in the available dataset rather than the country with the highest true fraud prevalence.
The original report references folder/drive locations for analysis assets, but the actual links are not included in the source text provided. Add the live repository/dashboard/notebook links if they are intended for the portfolio.
The original survey introduction states that responses were for academic research purposes. This wording is retained only in the appendix as evidence of the original survey instrument; it should not be used as the framing of the portfolio project.
