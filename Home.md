# Official documentation
This programs assumes you know the theorem and respect the conditions, if you don't, learn them to get accurate results.

Pythagorean theorem argument syntax = pyth theo [SIDE-NAME*=[SIDE-LENGTH]*] [SIDE-NAME*=[SIDE-LENGTH]*] [HYP-NAME*=[HYP-LENGTH]*]

If one side has no length, it will be calculated.
If all the sides contain each their length, the program assume you're trying to prove if the triangle is right-angled or not.

Note that eveyrthing between "* *" is optional and the results are accurate if the rules are followed.

RULES:

There must be at least two sides (hypotenuse included) with a specified length.

The hypotenuse (the longest side) must be the last argument, otherwise the results are inaccurate.

All the lengths must be the same  unit.

The hypotenuse at the power of 2 must be equal or superior to the sum of both sides (both to the power of 2).

The triangle must be right-angled if you're trying to calculate a side's length.

If any of the rules above aren't followed, the program will either display inaccurate results or exit.

Examples:
pyth theo A=5 B C=9 
Outputs the length of C with detailed steps.
pyth theo I=9 B=4.5 C=12.7
Verifies if the triangle is righ-angled.