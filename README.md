# The FFWF.ai AI Project

FFWF.ai (Final project for the Building AI course)


## Summary

FFWF stands for "Fight Fire with Fire". It's an AI project intended to streamline communication in the public sector. It's main purpose is to automatically detect if a long e-mail message is (mostly) AI generated, subsequently summarize it and give automatic feedback to the sender that the mail will be abbreviated before putting together an answer. 


## Background

The popularization of generative AI amongst the public has led to a significant rise in written communication in the public sector. Both the public and political representatives are using AI tools to pose questions, that legally have to be answered within a certain timespan by the public organisations that receive them. However, it has reached a point where it is actually impacting the ability to perform core tasks. This is partly due to more people asking questions because of the support they're getting by AI tools now. This is something that has to be solved on a legislative level however, and is beyond the scope of our tool. The other part of the problem however, is that these questions tend to be very verbose and riddled with subquestions that hardly add anything of actual value for whoever is asking them. They're automatically generated, without willful intent by the sender. But they eat up valuable public resources by analyzing these complicated questions and eventually answering them.


## How is it used?

The process would mainly act as an agent that screens incoming e-mails in the public sector, or other similar written communication.

If an e-mail is flagged as a question that has to be answered as a result of specific laws regarding transparancy in the public sector, it is put to a secondary test that determines if the question is mainly AI generated and if the question is so verbose that answering every single subquestion in it wouldn't add value for anyone concerned. If the e-mail is flagged on all accounts, the AI process will automatically alert the sender of the e-mail that their questions will be answered in an automatically AI-abbreviated form. The AI process will also automatically generate an executive summary style version of the verbose original question and send this version to whoever needs to follow up on it.


## Data sources and AI methods

Although dedicated AI-checkers exist, they're probably hard to directly and structurally implement them in business workflows. Finding or training a suitable data source will be part of the problem.

In essence this is a labeling problem. We want to know if the e-mail is AI generated (a sign that not everything in it is the result of a conscious decision), excessively long and with too many redundancies to be valuable enough to process it exhaustively by a human collaborator.


## Challenges

* In accordance with the European AI Act, human oversight will always be necessary in this case. And even if it weren't, specific human checkpoints, oversight and control would still have to be implemented in this process.
* There's some uncertainty about the legality of this approach. Strictly speaking, public organisations don't have a very good legal framework to defend them against such legal busywork. In theory a judgment could be made that the request of the sender of the e-mail is unreasonable, but the modalities surrounding a judgment like that are badly defined and will likely lead to follow-up procedures that eat away valuable public resources too. In the end, a special administrative judge would have to decide if the approach is valid according to the existing legal framework.
* The system has to be conservative in sharing information with external parties, in accordance with GDPR. Some capable detection tool might exist, but if it's not GDPR-proof it would be basically useless for this project.



## What next?

At this stage, the most likely approach would be to investigate if something can be set up through out of-the-box capabilities of existing systems.


## Acknowledgments

* Thanks to the Elements of AI Team for their cool introductory course and the push to think about it's practical usage.
