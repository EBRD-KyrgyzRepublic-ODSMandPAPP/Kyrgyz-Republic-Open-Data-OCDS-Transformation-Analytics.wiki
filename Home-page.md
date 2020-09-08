## Open Data OCDS red flags monitoring application for the electronic procurement system.

---

*The Open Data OCDS red flags monitoring application* is accessible to the public procurement unit of the Public Procurement Department with access control permissions, to ensure that each type of user has access to the appropriate level of public procurement information. The application detects irregularities in the public procurement procedures using algorithms based on indicators i.e. red flags.  A mix of indicators, preferably pointing in the same direction, will increase the probability that a case may indeed be corrupt (or non-corrupt). However, it will remain a probability unless there is a verdict that, in a particular case, corrupt behaviour or act has been proven beyond any reasonable doubt. The Open Data OCDS red flags monitoring application only points out to irregularities and cannot be used in isolation to judge that case is corrupt or non-corrupt. 

The detailed information about the red flag indicators, including their description, calculations, and data utilised, is presented in the Methodology for implemented red flag indicators and [the Read the Docs resource](https://kgz-indicators-docs.readthedocs.io/en/latest/). 

--------

| Dashboard title | Home  | 
| :---                             |:---                | 
|Dashboard purpose/problem statement |Depicts information about procedures with risks in the public procurement market with sets of filters which allow users to apply filters to display more detailed information in the context of various dimensions, e.g., date, region, procurement method, goods, and services classification, risk indicators.|
| List graphs displayed       | 1) Evaluated procedures, 2) Procedures with risks, 3) Share of risky procedures, 4) Total number of procedures |
|  List of values displayed   | 1) Value of risky procedures, 2) Number of risky procedures, 3)	Share of risky procedures, 4) Share of procedures without risks | 
|  List of tables displayed   | 1) Table of procedures | 
|  List of maps               | None    | 
|  List of KPIs are visualised    | 1)	Evaluated procedures, 2) Procedures with risk, 3) Share of risky procedures, 4)	Procedures, 5)	Number of red-flag indicators, 6) Number of raised red-flag indicators, 7) Number of contracting authorities, 8) Number of contracting authorities with risky procedures, 9)	Selected procedures, 10) Selected risky procedures, 11)	Selected contracting authorities, 12)	Selected red flags indicators * [Red-flags indicators methodology](https://my.huddle.net/workspace/36712039/files/#/folder/48300113/list)  | 
| List of tables displayed | 1)	TOP-10 Single Source Procurement Procedures; 2)	Procedure of the week | 
| Filter parameters | 1) Period: from date to date; 2) Contracting authority: ID, name, region; 3) Procedure: ID, procurement method, procedure status, procedure with complaints; 4) Subject-matter of the procurement: CPV; 5) Risk: risk type, risk level,  red-flags indicator  | 
| OCDS data required to produce the dashboard  | * [Information about participants](https://standard.open-contracting.org/latest/en/schema/reference/#parties); * [The tender section](https://standard.open-contracting.org/latest/en/schema/reference/#tender); *[The award section](https://standard.open-contracting.org/latest/en/schema/reference/#award); * [The contract section](https://standard.open-contracting.org/latest/en/schema/reference/#contract); * [Information about lots](https://extensions.open-contracting.org/en/extensions/lots/v1.1.4/); *[Information about requests for clarification (enquiry)](https://extensions.open-contracting.org/en/extensions/enquiries/v1.1.4/); * [Information about bids](https://extensions.open-contracting.org/en/extensions/bids/v1.1.4/) * [Contract section](https://standard.open-contracting.org/latest/en/schema/reference/#contract) | 
| Intended user  | the government | 

_Figure 41 Open Data OCDS red flags monitoring application - Home page_

![Home page](https://github.com/EBRD-KyrgyzRepublic-ODSMandPAPP/Kyrgyz-Republic-Open-Data-OCDS-Transformation-Analytics/blob/master/Images/Open%20Data%20OCDS%20red%20flags%20monitoring%20app/Home%20page_Open%20Data%20OCDS%20red%20flags%20monitoring%20tool.png)