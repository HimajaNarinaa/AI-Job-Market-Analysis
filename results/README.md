# Reading the results

Each row in [flags.csv](flags.csv) represents one posting. The pipe-separated skills column lists each matched term once. An ai_flag of 1 means the description matched an AI/ML or generative AI pattern.

| Files | What each row measures |
|---|---|
| [skills](skills.csv) | Count and percentage of all postings mentioning a skill, plus how many of those postings mention AI |
| [role](role.csv), [company](company.csv), [location](location.csv), [industry](industry.csv), [day](day.csv) | Total postings, AI matches and the percentage within that group |
| [ai_roles](ai_roles.csv) | Postings with AI keywords in the title and the subset also matching in the description |
| [daily_skills](daily_skills.csv), [industry_skills](industry_skills.csv), [location_skills](location_skills.csv) | Counts for each observed group and skill pair |
| [validation](validation.csv) | Average precision used to select a model |
| [test_metrics](test_metrics.csv) | Performance on employers held out from model selection |
| [errors](errors.csv) | Example mistakes, with observed keyword label, predicted label and uncalibrated score |

Percentages use a 0–100 scale. Model metrics use a 0–1 scale. Industry memberships and skills overlap, so summing across them can count a job more than once. The date is the original listing date in UTC.
