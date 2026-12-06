# AI Usage Log
## Entry 1 - Week 1 Lab
- Tool: GitHub Copilot Chat

- What I asked: create a python fille name grades.py and Write a Python function average(grades) that returns the average
of a list of numbers.

- What it gave me:
def average(grades):
    return sum(grades) / len(grades)

- What was wrong or missing:
if not grades:
        return 0

- How I checked it: through pytest error 'ZeroDivisionError'

- What I changed: added the if not grades: return 0 statement
