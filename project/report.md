# Project final report

**Due: Friday, December 11, 11:59pm**

For the final submission of your project, you should provide a 6-10 page report.
You will submit both your project report *and* your project code in Gradescope.

Your report may adapt the same document from your proposal, but it should be modified based on the following outline to include your results and conclusions.
Your report should contain the following sections (you may add additional subsection(s) as needed, but not additional sections) and should address at least the points outlined below.

Also, make sure that you address any feedback from your project proposal! For example, if there were some missing elements, or if there were any suggestions for things you should fix or describe.

As with the proposal, I recommend (but do not require) that the report be written in LaTeX.

**Report length:** Minimum 6 full pages, maximum 10 pages (not including references) -- these are hard cutoffs! If you need more material, you should include it only in an "appendix" and it may not be graded (at our discretion).
Do not change the font, margins or do other spacing tricks to fit within the page limit.

## Title and group members

## 1. Introduction and motivation

This section will be similar to your proposal.
However, please update it as needed:
for many of you, that will mean making it more
specific - being more specific about what you are
doing and why.
Also, please make sure to go through and updated what was in the "future tense" (i.e., we will build) to "past tense" (we have built, or we wanted to build and didn't), etc.

Please include at least one specific example program
in your language in this section!

1.1 **Problem domain and motivation.**

1.2. **Proposed language.**

1.3. **Proposed tool.**

1.4. **Scope and related work.**

1.5 **Response to Proposal Feedback**

Optional - include any changes/updates you made to address feedback on the project proposal and presentation.

## 2. Goals

This section should be updated from your proposal as follows.
Talk about the specific goals that you had at the time of your project proposal (as with the proposal, please structure as minimum goal, target goal, reach goal).

Which did you achieve? Which did you not achieve?
How did your goals change?

(You can keep this part brief - This will be addressed in more detail in your "Results" section below.)

## 3. Syntax and Semantics

Please make sure to update this from your proposal.

Please include:

- The full grammar for your language

- At least one additional example program

- A mathematical description of the semantics.

Some tips! The semantics doesn't have to be in
some fancy notation (something like the operational semantics that we saw in class).
It can be described, for example, using a reference
interpreter, as we did with HW1 BF and with some examples in class.

Try to describe it as carefully as possible! Your
semantics should be **unambiguous** (not informal),
and completely precise, at least, as precise as possible, described as a set of
```
(INPUT, prog, OUTPUT)
```
pairs. You should also describe specifically:
as a starting point, what are INPUT and OUTPUT for your language?

It can be in English, but I caution against using English too heavily: please describe carefully how every command in your language works, handling all edge cases.

Please aim for around 1-2 pages for the semantics.

## 4. Implementation

Instead of an implementation plan (that was in your proposal), here you should describe your actual implementation! Please make sure to update this from your proposal.

4.1. **Tool and language selection.** What tools and languages did you use for your project?

4.2 **Incorporating existing tools.**
What existing tools were incorporated in your final product, and why?
What did you develop from scratch?

2.2. **Architecture of your code.**
What component(s) are there in your final code and how do they interact? Which of them are implemented and which were you unable to implement? Consider drawing a diagram of all the components.

4.4. **Development.**
What functions, components, or modules did you have to build to bring about the above?
Which are the most difficult/substantial?

4.5. **Challenges.**

What were some of the biggest challenges?
Please include both addressed (i.e., we solved this) and unaddressed challenges (i.e., we still weren't able to or don't know how to solve this).

## 5. Results

This is a new section.

Summarize your results!

- On the implementation side, what happens when you run your code? Show some input and output! Which features did you implement, which did you not get to?

- What is the overall punchline of your work? Do you have a test case that shows everything worked?

Then, tie this back to your goals from the introduction.
Which goals that you set out to do were you able to complete?

Please note that it is not required that you complete all of the goals you set out to do! It's possible that some parts of your project ended up being too hard to complete.
You won't be graded on whether you completed all of your goals, but on whether: (1) you made a serious effort to do so; and (2) whether you describe and document clearly what it is you were able to do, as well as what you were not able to complete for the project, including any unimplemented code, bugs, unsound static analysis, not-fully-working optimizer or compiler, etc.

Please also state some details about the amount of effort required. For example, how many weeks did you spend on each component? How many lines of code did you write? You don't have to break these numbers up by different project members.
(Please note that there is no specific requirement that you write a certain number of lines of code. I'm more interested in whether you can explain your results clearly and what progress you were able to make. Lines of code is one way of describing at a bird's eye level the complexity of the various components that made it into your final code.)

## 6. Contribution statement

This replaces the "Collaboration plan" from your proposal.

**Contributors:**
Please include a list of the members of your group and what each person contributed to (in 2-3 sentences). For example, built components X, Y, Z, participated in weekly discussions, helped prepare the proposal (sections A, B, and C) and report (sections D, E, and F).

**AI statement:**
This year it is also mandatory to include an AI statement.
AI tools are allowed in the course syllabus.
Please state how you used AI, for which parts, and in what manner. What did you find it helpful/not helpful for?
Your grade will not be penalized for using AI.

## 7. Conclusions

Overall: What did you learn? Did you enjoy this project?
What was the most interesting or surprising part? What was the most difficult or challenging part?
What would you do differently if you did the project again?
Will you continue working on this code?
What features will you tackle next?

Please summarize your honest experience! The above are some of the questions to consider. I want to hear how the project worked for you. If you have any constructive criticism about how the project might have been better structured for the future, you can also share that here.

## References cited

Please include at least 5 citations for your final report.
At least 3 of these should be to research papers or textbooks.

Include any papers or websites related to what your project is going to do and citations at the bottom of your document.
This can be the same list of references from your proposal, or it can include additional references.
