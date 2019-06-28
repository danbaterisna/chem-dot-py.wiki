# chem.py

The utilities currently available include:

* mole, for working with molar masses
* ptable, for looking up periodic table info

## mole
`mole` assists in calculations involving the mole concept.

Invoke using `python chem.py mole ...`

Examples:

```
# Finds molar mass of NaCl
python chem.py mole NaCl

# Finds mass of X moles of methane
python chem.py -g X CH4

# Finds moles in X grams of magnesium hydroxide
python chem.py -m X Mg(OH)2
```

## TODO

My methodology is just to add stuff I find I do repetitively when doing problem sets. Pull requests appreciated.

* Document the code
* Decide if `ptable_data.txt` should be in another format
* Add all 118 known elements to `ptable_data.txt`
* Implement % composition by mass
* Implement finding theoretical yields
* Implement finding moles of specific amounts in substances