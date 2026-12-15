# CMP 128 – Computer Science I (Java)

## Weeks 2–3, Lab 1: Box Office and Interest Earned

**Blackboard item:** Lab Assignment 1, Week 2 & 3 Activities.

Read **Assignment 1.docx** in Blackboard Ultra before starting. It contains the full prompts, rules, and any sample input or output. If this guide and the handout differ, follow the Blackboard handout.

### Learning Objective

Read numeric and text input, use arithmetic to calculate results, and format a labeled report.

### Java Starter Files

Keep the supplied Java source files in the repository root. The filenames below match the starter files; follow any class and file names explicitly required by the Blackboard assignment.

#### Problem 1: `BoxOffice.java`

Ask for the movie title and the number of adult and child tickets sold. Use **$10.00 per adult ticket** and **$6.00 per child ticket**. Report the movie title, both ticket counts, gross box office proceeds, the theater’s net proceeds, and the amount paid to the distributor. Use the theater share implied by the handout’s sample report (20% of gross); the distributor receives the rest. Format dollar amounts to two decimal places and follow the report layout in the handout.

#### Problem 2: `InterestEarned.java`

Ask for the starting principal, annual interest rate, and number of compounding periods in one year. Assume no other deposits. Calculate the one-year balance using `principal × (1 + annual rate as a decimal / periods)^periods`. Report the interest rate, number of compounding periods, principal, interest earned, and ending balance. Use the handout’s report as the formatting reference.

### Review Your Work

Try the sample values from the handout. Check the dollar formatting, and verify that net proceeds plus the distributor’s share equals gross revenue.

Complete [AI-Use-Report.md](AI-Use-Report.md) and follow the [AI Use Policy](AI-Use-Policy.md). Use Copilot for hints and debugging guidance, not to write the solution.

### Getting Started

1. Open this starter repository and select **Use this template → Create a new repository**.
2. Choose your personal GitHub account, name the repository `LastName-FirstName-CMP128-Week02-03-Lab01`, and set it to **Public**.
3. Clone your **own** repository, not the instructor’s starter repository. Open the folder in Visual Studio Code or the Java IDE specified in class.
4. Complete the assignment and test all Java programs.

### GitHub Submission

Verify that `origin` points to your own repository. Commit and push your completed `.java` files. Run these commands one at a time from your repository:

```bash
git status
git add .
git commit -m "Complete Weeks 2–3, Lab 1"
git push origin main
```

Open your repository on GitHub and confirm that your latest Java files appear. Keep the Word document, screenshots, and personal information in Blackboard, not in the public repository.

### Blackboard Ultra Submission

Submit one Word document named `LastName_FirstName_CMP128_Week02-03_Lab01.docx` containing:

- Student’s name
- Course and section number
- Week and lab number (Blackboard Lab Assignment 1)
- Special instructions or comments about running the programs
- Problems encountered
- Complete Java source code
- Input screenshots, if applicable
- Output screenshots
- Completed GitHub Copilot Use Report
- Link to your public GitHub repository

Submit the Word document through Blackboard Ultra by the deadline. **A GitHub upload alone does not count as submitting the lab.**
