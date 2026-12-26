# Open Grading Lab

A small MIT-licensed educational reference by ScaleBySalman. Practice grade arithmetic in a browser, inspect the formulas, and reuse the source in your own classroom or student project. No build step, account or stored student data.

## Run it

- [Open the live lab](https://scalebysalman.github.io/).
- Or download the repository and open index.html in a browser. It uses standard HTML, CSS and JavaScript.

## What is included

| Tool | Method | Example |
|---|---|---|
| Test score | earned points / possible points × 100 | 17 / 20 = 85% |
| Final exam target | (target − current × (1 − weight)) / weight, with weight as a fraction | 88% current, 90% target, 40% exam → 93% required |
| Semester grade | weighted average of term and exam | 84% × 70% + 90% × 30% = 85.8% |
| High school GPA | mean of illustrative equal-credit grade points | (4 + 3 + 3.7) / 3 = 3.57 |
| College GPA | sum(points × credits) / total credits | (4×3 + 3×4) / 7 = 3.43 |

The reusable functions are score(earned, possible), finalRequired(current, target, weightPercent) and weighted(values, weights) in index.html. For example:

~~~js
score(17, 20); // 85
finalRequired(88, 90, 40); // 93
weighted([4, 3], [3, 4]); // 24 / 7
~~~

## Manual checks

Run the default examples above. Try zero possible points (invalid), earned points greater than possible (invalid), and a 90% current grade with a 100% target and a 10% final (required score above 100%). Grade scales, credit rules and exam weights vary by school. This is a reference, not an official transcript or grade guarantee.

## Further practice

- [Test score calculator](https://scalebysalman.com/tools/test-grade-calculator/) for question counts, points and partial credit.
- [Final exam grade calculator](https://scalebysalman.com/tools/final-grade-calculator/) for planning an exam score.
- [Semester grade calculator](https://scalebysalman.com/tools/semester-grade-calculator/) for course components.
- [High school GPA calculator](https://scalebysalman.com/tools/high-school-gpa-calculator/) and [college GPA calculator](https://scalebysalman.com/tools/college-gpa-calculator/) for additional coursework scenarios.

## License and contributions

MIT. See LICENSE. Suggestions and reproducible bug reports are welcome through GitHub Issues. Keep examples fictional and do not submit names, transcripts or other private student information.
