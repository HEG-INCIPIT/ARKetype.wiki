# Python Script to mint CSV File
## Requirements
- For python 2.7, use this script file [here](https://github.com/HEG-INCIPIT/ezid-client-tools/blob/heg/batch-register.py). 
- For python 3.x, use this script file [here](https://github.com/HEG-INCIPIT/ezid-client-tools/blob/heg/batch-register3.py). 
  - ⚠ Make sure to get the script from the **heg** branch!
- A CSV file containing datas
- A mapping file (Described [below](#mapping-file))

## The Command
```bash
python batch-register.py -c <USER> -s <SHOULDER> <OPERATION> <MAPPING> <CSV>
```
### Parameters
-c \<USER\>: User on the interface. Currently, the only one usable is called **apitest**

-s \<SHOULDER\>: The shoulder you want to mint on, for example
  - The current only one that works with apitest is **ark:/99999/fk3**

\<OPERATION\>: create, mint or update 

*In the following examples, I'll be using the **mint** operation as a basis.*

*Create and update requires a column with the _id (the identifiers created, i.e.: ark:/99999/dd20dfei23h) otherwise it won't work.*

\<MAPPING\>: Path to the mapping file

\<CSV\>: Path to the CSV file

### Usage Example
```bash
python batch-register.py -c apitest -s ark:/99999/dd20 mint /path/to/my/mapping/file /path/to/my/csv/file
```
## Mapping file
The mapping file can currently gets 2 profile, ERC (the one by default when using ARKs) or Datacite (the one used by DOIs)

⚠  Please note that the examples cannot be used because the URL aren't valid ones!
### Profile ERC
This profile requires 4 values, other can be added but won't show up!

Let's image we have this file (formatted to make it clear, shouldn't have this much spacing!)
```CSV
http://example1.com, John Smith   , An example of Minting CSVs Volume 1, 2020
http://example2.com, Jake Smith   , An example of Minting CSVs Volume 2, 2020
http://example3.com, Johanne Smith, An example of Minting CSVs Volume 3, 2020
http://example4.com, Jane Smith   , An example of Minting CSVs Volume 4, 2020
http://example5.com, Daniel Smith , An example of Minting CSVs Volume 5, 2020
```
To mint this data to Incipit, the mapping file should be the following:
```
_profile = erc
_target = $1
erc.who = $2
erc.what = $3
erc.when = $4
```
### Profile Datacite
DataCite is a bit more complex, but here's a simple case with what I think to be the minimum requirement:
```
"Smith, John",Minting DOIs 1,Incipit,2020,Text,https://example1.org
"Smith, Jake",Minting DOIs 2,Incipit,2020,Text,https://example2.org
"Smith, Jane",Minting DOIs 3,Incipit,2020,Text,https://example3.org
"Smith, Will",Minting DOIs 4,Incipit,2020,Text,https://example4.org
"Smith, Dave",Minting DOIs 5,Incipit,2020,Text,https://example5.org
```
```
_profile = datacite
datacite.creator = $1
datacite.title = $2
datacite.publisher = $3
datacite.publicationyear = $4
datacite.resourcetype = $5
_target = $6
```
The name is inside "" in the CSV because Datacite require the format: `Last Name, First Name` which might confuse the CSV format.

You can alternatively do the following:

CSV   : 
`Smith,John,Other Data`

Mapping : 
`datacite.creator = $1, $2`

⚠ Datacite contains a lot more values that can be used but I haven't been able to explore them all yet!