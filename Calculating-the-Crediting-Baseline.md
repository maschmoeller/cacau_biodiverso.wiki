Worflow for the calculation of the Crediting Baseline, as seen in Step 8 of the Application of Methodology section of Verra SDVista Nature Framework v1.1.

The calculation follows a stepwise process specific to the method selected. For the Cocoa Biodiverse Project, the method used was the Ecoregional Rate of Change Method.
Below are the process descriptions for each step.

Step E1. Identify relevant ecoregion

The project is located within the Southern Coast of Bahia ecoregion (Dinerstein et al., 2017). The ecoregion covers not only the southern part of the state of Bahia, but most of the state’s coastal area to the north and a large part of the state of Espirito Santo to the south. Because the project is focused on a small part of the ecoregion where cabruca agroforestry is traditional, it is subject to particular socioeconomic conditions and threats to biodiversity [(Secretariat of Culture of the State of Bahia, n.d.)](https://www.zotero.org/google-docs/?OTp9U0). According to section 4.2.10 of the Nature Framework, under “Methodology Deviations and Revisions”, deviations from the methodology are permitted for the criteria and procedures relating to monitoring or measurement when they do not negatively affect the conservativeness of the quantification of the benefit. Limiting the ecoregion of the project to an area that shares similar socioeconomic conditions and threats to biodiversity and its habitats increases precision and, thus, improves the accuracy and conservativeness of measurements. Hence, the project team opted to limit the ecoregion to the Southern and Lower Southern Coast of Bahia, known as the cacao producing region (“Zona Cacaueira”).
See map [refer to file] for the detailed geographical location the ecoregion.

Step E2. Choose Condition indicator(s) to estimate ecoregional rate of change
Identify one or more of the project's Condition indicators to be used for the crediting baseline. Indicate whether the indicator is a proxy for a target indicator.
Provide the credible source for the indicator's data and demonstratre its compliance with the data requirements in Section 7.5.4.
If a proxy, identify the specific indicator that will be used, provide its credible source, and justify its use. Such justification must include:
* Demonstration that a reasonable attempt was made to search for datasets for the project's Condition indicators and explanation for why the requirements in Section 7.5.2 cannot
be met
* The proxy's appropriateness for the target indicator
* Its compliance with the data requirements in Section 7.5.4 and the proxy requirements in Section 7.5.3
Specify a reference value for the proxy indicator, indicating which approach was used to set the reference value, and justify its compliance with the relevant requirements in
Sections 7.3.9 - 7.3.24.

Step E3. Obtain historical values for Condition indicator(s)

Provide a dataset (as an Excel workbook in .xls or .xlsx file format) containing the Condition indicator(s) values for all available time-steps in the historical period to a maximum of 10 years prior to the project start date.
The historical values for the condition indicator, from 2014 to 2023, are shown in table 4 and in the file “Historical_condition.xlsx”.

Step E4. Standardize historical ecoregional Condition indicator(s)
Standardized values were obtained dividing the percentage of habitat amount of the ecoregion of each step-time by the reference value obtained in Step 2. Calculations were performed in R (R Core Team, 2024) and can be found in the file “Step E4.R”. A table with the results can also be found in the file “Baseline_Condition_Standardized.xlsx”.
The standardized ecoregional Condition indicator for each available time step in the historical data was calculated by dividing it by the indicator’s reference value (Step 3 in Section 7.3), using the following formula provided in the Nature Framework methodology and the results are summarized in the Table below:
[insert formula]
[insert table]

Step E5. Calculate linear rate of change of Condition indicator(s) over time, and Step E6. Set estimated crediting baseline

The rate of change of condition indicator over time was calculated by applying a linear regression to the standardized historical time series of the Condition indicator. All processing was performed in R (R Core Team, 2024) and the scripts describing the processing can be found in the file “Step E5_E6.R”). This linear regression estimates the annual rate of change in habitat amount in the ecoregion. Estimated historical annual rate of change = -0.00218
𝐶-t = ΔC * t + e-t
Where:
C-t = Composite standardized Condition indicator at time-step −t
ΔC = Estimated historical annual rate of change
t = Total number of time-step
E-t = Random error term at time-step −t

