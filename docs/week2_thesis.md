# Week 2 thesis document (as submitted)

Team 8, INFO 492 C, Week 2. Converted from the submitted Google Doc *Thesis, Coordination Posture, Design*; text unedited (including the "[X]" placeholder we left in the limitations). The final verdict on this thesis is in the [root README](../README.md#final-analysis).

**Thesis**

Unclear questions and missing context can make RFIs harder to understand and review. In the article of RFIs: A contractor’s guide to requests for information (2025), the author recommends making requests specific and providing enough background information. So from a subcontractor’s perspective, we propose adding an AI review step to an existing RFI form. The agent would check for missing details, unclear questions, and document references before the RFI is sent to the general contractor (GC). Our thesis is that this process can reduce median GC first-review time by at least 25% compared with the same form completed without AI assistance, without increasing information errors. The 25% reduction is our proposed target. We will test this claim through our demos during the quarter.

Medina and Tell (2025) recommend asking clear, specific questions, and also including enough context in an RFI. This context may include where the issue occurs, which work and what people it affects, and more importantly, when is the deadline for an answer. These details could better help the recipient understand the request. If important information is missing, the GC may need to ask the subcontractor for more details before moving forward, which will take extra time and effort. So we can come to the conclusion that checking the information before submission could reduce extra communication and review work, which can be important. However, this guidance does not prove that AI will save time. Our proposed experiments will test whether AI assistance improves this process.

Procore already offers an AI feature that helps users draft RFIs and find related project information (Procore). Building on this approach, we propose testing an AI check before submission. And the agent would flag missing context, unclear questions, and document references that need checking. If something is unclear, it would automatically ask the subcontractor to provide missing information before submitting it to a GC. Each suggested reference would include its source so the user could verify it. The subcontractor would review the suggestions and approve the final request. Also following the limits on agent authority discussed in class, the AI would not approve design changes or authorize construction work.

We plan to use public documents from a completed construction project. If real RFIs are unavailable, we will create practice examples from these documents and label them as simulated. Our proposed demos will test finding missing details, checking references, improving drafts, and sending the final RFI to the GC. We will compare the same form with and without AI, using examples of similar difficulty. And we will time the GC from opening an RFI to deciding whether it can move forward or needs more information. Then we compare median review times and count errors and requests for clarification. We will also record how long subcontractors spend preparing each RFI. The article Work-in-Process and Construction Project Information Flows (2009) found that having more RFIs waiting for review was linked to delays. Our study focuses on how long the GC spends on the first review. It does not measure the total time needed to resolve an RFI or complete the project.

Reference:

Medina, H., & Tell, J. (2025, October 3). RFIs: A contractor’s guide to requests for information. Procore. [<u>https://www.procore.com/library/rfi-construction</u>](https://www.procore.com/library/rfi-construction)

Procore. Draft an RFI with Procore AI (Beta). [<u>https://support.procore.com/products/online/user-guide/project-level/rfi/tutorials/draft-an-rfi-with-assist</u>](https://support.procore.com/products/online/user-guide/project-level/rfi/tutorials/draft-an-rfi-with-assist)

Chang-Sun Chin (2009) Work-in-Process and Construction Project Information Flows [<u>https://www.iglc.net/papers/details/629</u>](https://www.iglc.net/papers/details/629)

**Project Portal:** https://pbcchicago.com/opportunities/advertisement-for-bids-contract-c1604-robert-nathaniel-dett-elementary-school-annex-and-renovations/

**Dataset**

**Our projects**

We will use public documents from one finished construction project: the Robert Nathaniel Dett Elementary School Annex and Renovations in Chicago. This project built a new one-story building next to an old school and also renovated the old school. It was finished in 2024. Because it was a public project, all of its bid documents were shared online, including six addenda with real RFIs and answers.

Why we chose them

We chose this project because it is finished and the documents are free to use. All six addenda are on one official website, so no files are missing. The RFIs are real questions from contractors, and the architect gave real answers. The RFIs also use the same format ("Question" and "Response"), so it is easy to turn them into a table. Each addendum also shows which drawings were changed. We can use this as the correct answer when we test our AI agent.

Reference:

<u>Project page with all addenda:</u> <u><https://pbcchicago.com/opportunities/advertisement-for-bids-contract-c1604-robert-nathaniel-dett-elementary-school-annex-and-renovations/></u>

Our team folder with all files: [<u>INFO492 Team8 - Dett Dataset</u>](https://drive.google.com/drive/folders/1QbSBhmrEdmVSOXmA66Ni5_6vrQXvotdU?usp=sharing)

**How we will organize the data**

We will put each RFI into one row of a CSV file. Each row will have:

| **Field**         | **Meaning**                                                     |
|-------------------|-----------------------------------------------------------------|
| rfi_id            | RFI number                                                      |
| source_file       | Which addendum it comes from                                    |
| date              | Date of the addendum                                            |
| question          | The question                                                    |
| response          | The architect's answer                                          |
| referenced_sheets | Drawings mentioned in the question                              |
| issue_type        | Type of problem, like a drawing conflict or missing information |
| is_simulated      | Real or simulated                                               |

We will also make a list of all drawing numbers from the drawing list in the addenda. Then the agent can check if a drawing in an RFI really exists.

**Simulated data**

These RFIs come from the bid stage. But our project is about RFIs from a subcontractor to a GC during construction. So we will rewrite some real RFIs in this format. We will follow these rules:

1.  Keep the same problem and drawing numbers.

2.  Add information a subcontractor would include, like location, deadline and impact.

3.  Make some versions with missing or wrong information, to test if the agent can find the problems.

4.  Mark every rewritten RFI as "simulated" and link it to the original RFI.

**Limitations**

- The RFIs are from the bid stage, not construction, so our rewritten RFIs are not fully real.

- We cannot get the full original drawings for free. We only have the changed drawings and the drawing list in the addenda.

- We only have about \[X\] real RFIs from one project, so we will add simulated ones to get more data.

**Four demo concepts**

1.  Find missing details: test if the agent notices missing information, like location or deadline, in an RFI.

2.  Check references: test if the agent finds wrong or missing drawing numbers by checking our drawing list.

3.  Improve the draft: the agent suggests a clearer question with sources, and the subcontractor approves the final version.

4.  Send to the GC: the GC team reviews RFIs with and without AI, and we compare review time, errors, and clarification requests.

**Coordination Posture:**

Our coordination posture involves five parties, but only three are active in our experiments. As the subcontractor, Team 8 writes each RFI, reviews the AI agent’s suggestions, and approves the final version before it is sent to the general contractor. The GC performs the first review and decides whether to forward the RFI to the architect or return it for more information, and we time that decision. The AI agent flags missing context, unclear questions, and drawing references that don’t appear in our drawing index, and cites a source for each suggestion so the subcontractor can verify it. The agent never submits an RFI on its own, approves design changes, authorizes work, or commits to cost or schedule changes. The design team is represented by the Dett architect’s real answers and addendum drawing changes, which serve as our correct answers for testing. The owner, the Public Building Commission of Chicago, becomes involved only if an RFI answer leads to a cost or time change through a change order. RFIs are the main artifact in scope, along with the drawings, addenda, and the drawing-number index the agent checks references against. Submittals and change orders are out of scope because they follow separate approval processes, and daily reports and inspection records are not available in the Dett public documents. We will test this posture through the four demos.

**Team Web Presence**:  
[<u>https://muhamed-hashi.github.io/team8-rfi-thesis/index.html</u>](https://muhamed-hashi.github.io/team8-rfi-thesis/index.html)

**Individual contribution statement:**

Vincent Ma, Project Lens and Demo Concepts, I looked for public construction projects with real RFIs and chose the Dett Elementary School project in Chicago as our dataset. I downloaded all the project files and put them in our shared folder. I wrote the Project Lens section, which explains why we chose this project, how we will organize the data, how we will make simulated RFIs, and the limits of our data. I also wrote the four demo concepts in the Coordination Posture section and made the slides for the dataset, data preparation, and demos.

Jinkun He, Research and Team Thesis, I researched RFI communication problems and existing AI tools. I wrote the 500 words team thesis, including our proposed target of reducing GC first-review time by at least 25% without increasing information errors, and added supporting references. I also created the cover, research background, and thesis slides, prepared my script, and recorded my presentation.

Muhamed Hashi, Website & Coordination Posture, built and published the team website on GitHub Pages to present our thesis and track our coordination experiments, and drafted the coordination posture section covering the parties involved and the artifacts in scope.
