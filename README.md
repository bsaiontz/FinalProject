# FinalProject

The premise of this project was to direct the agent to assist screeners at the personal injury law firm I work at. Most of the time, screeners will be taking calls back to back for hours and they have to make an accept/reject decision on the spot while talking to the prospective client. 

The main things they have to evaluate are whether there was clear liability and whether the statute of limitations is still more than 6 months away. This can be simple for auto accidents, but gets very tricky for medical malpractice cases.

When screening a case, the screener has to write out the name, date of birth, and facts regarding the case into a file.

I've made a case evaluation tool that has the agent seek out parameters and then writes a case note right into the screening file. The agent cleanly puts in some facts and then evaluates the statute of limitations, fault, case value, a letter grade for how good the case is, and then an accept/reject decision. After that, the agent puts a short summary of the case.

I also made a statute of limitations tool where I tried to do a similar task but through basic coding. The agent still finds some paramters but the coding is my doing. Here, I made a decision tree for the statute of limitations and imported datetime to help work with the dates. This also appends a case note to the screening file with some useful information.

This project is based off of the agent code we had from chapter 9 in the textbook. I edited the bottom of the code to make the project viewing easier. Instead of a while loop with user inputs for messages, I got rid of the loop and just set the user message to "use both the case evaluation tool and the statute of limitations tool on the fact1 text file." All that is needed is to hit run on the agent file. The agent will respond in terminal with its case evaluations, but will also append them to each screening file in fact1, fact2, and so on. 

The agent will run both the statute of limitations tool I made and the case evaluation tool that relies on the agent's judgment. Both will be appended to each text file and I've put headers with one as "Blake's Case Note" and the other as "Agent Evaluation."

I found that the capabilities of the agent makes a task like this that would take hours and hours of coding into just a few lines of code. With simple python coding, there is also no real introduction of basic reasoning that would allow for a fault evaluation, case valuation, or grade. In all, I learned during this project that these agents have completely changed the capabilities of using coding to assist in everyday tasks and it was really cool to see it in action, especially seeing that it completely outdid my best efforts at doing the same task.

