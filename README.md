# VAcademyQuestionBank
Yr 11 and 12 Standard, Advanced and Extension 1 question generators for questionbank.

Future plans for implementing Extension 2 questions as well as other year groups (K-10)

Current flow is generate random math questions using python libraries:
- SymPy: Quadratic Equations, Algebra, Calculus
- NumPy + Random: Statistics, Probability, Matricies
- Matplotlib: Graphs for Functions, Trigonometry and Calculus

Use PostgreSQL library (psycopg2) to connect, query, insert and manage transactions in question bank database.

I plan on adding every randomly generated question into the question bank and tag them based on the following difficult categories: 
- Standard
- Standard Hard
- Advanced
- Advanced Hard
- Extension 1
- Extension 1 Hard

Future ideas include printing a random set of questions with the above tags, then storing it in a separate database under a students name. This way, any questions I provide to a student for a worksheet are recorded, and I won't make the mistake of providing the same set of questions. 

Will also set a special tag for questions that were in past papers. This way I can mix questions from past papers, to create a new never before seen HSC paper but with the same quality questions. This way, when students are answering past paper questions, hey don't just memorise them, and will feel like they're solving them for the first time.
