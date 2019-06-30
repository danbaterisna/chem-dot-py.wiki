
***
# chem.py

The utilities currently available include:

* mole, for working with molar masses
* ptable, for looking up periodic table info
* compd, for compound information

This aims to give a sketch of chem.py's utilities. When in doubt, `-h` is your friend.

## mole
`mole` assists in calculations involving the mole concept.

Invoke using `python chem.py mole ...`

Examples:

```bash
# Finds molar mass of NaCl
python chem.py mole NaCl

# Finds mass of X moles of methane
python chem.py -c moles grams X CH4

# Finds moles in X grams of magnesium hydroxide
python chem.py -c m g X Mg(OH)2

# Finds number of atoms in X grams of carbon
python chem.py --conv grams items X C
```

## ptable
`ptable` encodes periodic table information.

Invoke using `python chem.py ptable ...`

Examples

```bash
# Information on helium
# These are all equivalent.
python chem.py ptable -a 2
python chem.py ptable -s He
python chem.py ptable -n helium # case insensitive
```

# compd

`compd` helps in compound-wise properties.

Invoke using `python chem.py compd ...`

Examples:
```
# Find empirical formula of glucose
python chem.py compd empi C6H12O6

# Find molecular formula of acetone
python chem.py compd molec (CH3)2CO

# Find percent composition by mass of sulfuric acid
python chem.py compd pcbm H2SO4
```

# interact/iexit

`interact` enters interactive mode, where you can enter commands without the `python chem.py` prefix.

`iexit` exits from interactive mode.

## TODO

My methodology is just to add stuff I find I do repetitively when doing problem sets. Pull requests appreciated.

* Document the code
* Decide if `ptable_data.txt` should be in another format
* Add all 118 known elements to `ptable_data.txt`
* Add an interface when chem.py is run standalone, to make it more accessible to non-CLI users

* Implement finding theoretical yields
* Implement reaction stoich, limiting reagents
* Implement reaction balancing

***
These are finished:

* Implement % composition by mass
* Implement molecular/atomic counts in `mole`

***
These ideas were discarded.
* Implement finding moles of specific amounts in substances: One could use `compd molec` to find the count of that atom, then use that, along with the output of `mole --conv X moles`.