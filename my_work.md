UVCE Marvel GitHub Task – Nischith Shetty

Hey! I'm Nischith Shetty ("@nischithshetty7"), and this repository contains my work for the UVCE Marvel GitHub task.

The assignment involved identifying and fixing bugs in five assigned Python functions and resolving a merge conflict in another file.

Here's a quick overview of how I approached it.

1. Assigned Functions

I went through all five assigned functions, checked their logic against the expected behaviour, and made changes wherever necessary.

File| Function| Result
"digital_campus.py"| "multiply_student_id_factors()"| Fixed
"marvel_makerspace.py"| "unique_laser_job_sorted()"| Already correct
"canteen_and_mess.py"| "scaled_coffee_counter_values()"| Fixed
"sports_and_fitness.py"| "is_badminton_within_bounds()"| Already correct
"fest_and_clubs.py"| "adjusted_coding_contest_amount()"| Fixed

2. Bugs I Fixed

These were the three issues I identified:

- "scaled_coffee_counter_values()" – Corrected the comparison operator from "> 38" to ">= 38".
- "multiply_student_id_factors()" – Fixed the initial product value from "0" to "1" so multiplication works correctly.
- "adjusted_coding_contest_amount()" – Corrected the order of arguments passed to the "apply()" function.

The other two functions were already working as expected, so I left them unchanged.

3. Merge Conflict Resolution

I also worked on the merge conflict exercise in "campus_registry.py".

The goal was to preserve the functionality from both branches instead of keeping only one side.

I resolved the conflict so that the function returns both sets of registered clubs and the complete lab operating-hours schedule.

4. Verification

After completing the changes, I ran the provided verification script:

python ci_check.py --user nischithshetty7

The script confirmed that all five assigned functions were correct and the merge conflict was resolved successfully.

Final result: All local assignment checks passed!

5. Related Links

- Issue: #380
- Pull Request: #381

---

Final Thoughts

This task gave me a chance to work with Python debugging, understand how Git handles merge conflicts, and get more comfortable with the GitHub pull request workflow.

It was also a good opportunity to understand why checking existing code is just as important as fixing broken codes.

Thanks to the UVCE Marvel team for providing this task!
