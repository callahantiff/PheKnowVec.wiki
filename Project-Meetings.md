# Meeting Minutes  
This page provides a record of project-related meetings and discussions. The goal of this page is to help keep collaborators informed about key-ideas and important discussion points related to this project.

**UPDATE 03/13/2019:**
- Meeting minutes will be documented as issues moving forward
  - You can access all meeting minutes via the [Meeting Project Board](https://github.com/callahantiff/PheKnowVec/projects/4)
- Meeting minutes prior to the migration are archived below

<br>

***

> ## Meeting Menu
>   * [Meeting 1 - 03/07/2019](#meeting-1)  
>   * [Meeting 2 - 03/12/2019](#meeting-2)
>
> ### Meeting 1
> **Date:** Thursday, March 7th, 2019  
> **Topic:** PheKnowVec Evaluation  
> **Attendees:** [tdbennett](https://github.com/tdbennett)
>  
> Dr. Bennett and I met today to discuss the first PheKnowVec manuscript. The goals of the meeting today were:  
> 1. Talk about the experimental evaluation plan for the manuscript; see [Issue #5](https://github.com/callahantiff/PheKnowVec/issues/5)  
>     - We discussed what experiments were planned for each of the three barriers (i.e. generalizability, translatability, and scalability). The plan for each barrier has been updated in the [analysis and evaluation plan](https://github.com/callahantiff/PheKnowVec/wiki/PheKnowVec-Manuscript%3A-Analysis-and-Evaluation-Plan/_edit).  
>     - I am going to create a simple figure that provides an overview of each planned experiment. It is my intention that this figure can be used to help structure the code and explain our approach to collaborators and/or future users of the method (hopefully 😄). 
> 2. Discuss my plan to use this GitHub repository as a project management tool (in an effort to make this project more reproducible).  
>     - [tdbennett](https://github.com/tdbennett) is onboard with plan for using repository for tracking project process, asking questions, and specifying tasks to be completed (in addition to using it for version control of code).  
>     -  I will add [mgkahn](https://github.com/mgkahn) and [LEHunter](https://github.com/LEHunter) to the repository later today.

> **Other topics discussed:** Add co-authors from NLM abstract as collaborators to project and list on Wiki homepage; see [issue #10](https://github.com/callahantiff/PheKnowVec/issues/10)
>
> <br>
>
> **Tasks:**  
> - [X] Generate figure to help explain experimental evaluation; see [Issue #8](https://github.com/callahantiff/PheKnowVec/issues/8)  
>  
>
> <br>
>
> Return to [Meeting Menu](#meeting-menu)
> ______
>
> ### Meeting 2
> **Date:** Tuesday, March 12th, 2019  
> **Topic:** PheKnowVec Evaluation  
> **Attendees:** [mgkahn](https://github.com/mgkahn)
>
> The goal of this week's meeting with [Dr. Kahn](https://github.com/mgkahn) is to discuss the following:
> 1. Review repository:
>     - [X] [Projects](https://github.com/callahantiff/PheKnowVec/projects), [issues](https://github.com/callahantiff/PheKnowVec/issues), [Wiki](https://github.com/callahantiff/PheKnowVec/wiki)
>       - [Dr. Kahn](https://github.com/mgkahn) and I spent some of our meeting time today going through the different aspects of the GitHub repository. This was a good exercise as it allowed me to explain how I envisioned the project being used as a reproducible research tool. It also made me realize that I needed to create some extra documentation that my collaborators could use to interact with the repository. I have added that documentation [here](https://github.com/callahantiff/PheKnowVec/wiki/Using-GitHub-as-a-Reproducible-Research-Platform) as well as have started to create documentation for [guidelines](https://github.com/callahantiff/PheKnowVec/wiki/My-Reproducible-Repository-Guidelines-%F0%9F%98%83) on using the repository in a reproducible manner.
>     - [X] Go over [experimental design plan](https://github.com/callahantiff/PheKnowVec/wiki/Initial-Manuscript:-Analysis-and-Evaluation-Plan)
>       - [Dr. Kahn](https://github.com/mgkahn) and I were unable to go through every aspect of the evaluation plan. He has agreed to review the wiki and provide feedback.
>
> 2. Get feedback on two important tasks:
>     - [X] Finalize phenotype documentation and code sets; see [Issue #2](https://github.com/callahantiff/PheKnowVec/issues/2)   
>       - [Dr. Kahn](https://github.com/mgkahn) and I went through some of the documentation so I could verify that the approach I was taking for representing the phenotype logic was correct. My initial approach has been approved, but I will periodically verify this with [Dr. Kahn](https://github.com/mgkahn) during our upcoming standing meetings.
>     - [X] Discuss pros/cons of clinical validation plan for small subset of phenotypes 
>       - [Dr. Kahn](https://github.com/mgkahn) and I discussed this and have decided that we will not initially pursue chart-review as validation and will instead try to rely on using the patient's full record in the de-identified data set. If reviewers request a more extensive review, we will pursue IRB approval for having a small subset of the results validated. Additionally, we have decided that we will discuss this again once we have some initial results generated. If the results are very promising, we will set a meeting with [Sara Deakyne Davies](https://github.com/saradeakyne) to get her feedback on our plan. If this is approved, we will move forward with submitting an IRB proposal. An [issue](https://github.com/callahantiff/PheKnowVec/issues/23) has been added for this.
>     - [X] Discuss running CHCO DEID and MIMIC 3 OMOP on GCP VPNs; see [Issue #6](https://github.com/callahantiff/PheKnowVec/issues/6)
>       - This should be fine, assuming that we do not violate any of our agreements with CHCO. [Dr. Kahn](https://github.com/mgkahn) and I will meet with [Sara Deakyne Davies](https://github.com/saradeakyne) once we are closer to being ready to run the analyses, to verify the details of approach for processesing data on GCP VPNs.
>
> <br>
>
> **Tasks:**  
> - [X] Send Dr. Kahn link to analysis plan for review (sent via [**Issue #**]() on 03/13/19)
> - [ ] Draft SQL queries to generate case/control cohorts for each phenotype
>
<br>
>
Return to [Meeting Menu](#meeting-menu)
______

