# Python Script to mint CSV File
## Requirements
- Python 2.7
- The script file [here](https://github.com/HEG-INCIPIT/ezid-client-tools/blob/heg/batch-register.py). Make sure to get the script from the heg branch!
- A CSV file containing datas
- A mapping file (Described below)

## The Command
```bash
python batch-register.py -c <USER> -s <SHOULDER> <OPERATION> <MAPPING> <CSV>
```
### Parameters
-c \<USER\>: User on the interface. Currently, the only one usable is called **apitest**

-s \<SHOULDER\>: The shoulder you want to mint on, for example: ark:/99999/def32

\<OPERATION\>: create, mint or update

\<MAPPING\>: Path to the mapping file

\<CSV\>: Path to the CSV file

### Usage Example
```bash
python batch-register.py -c apitest -s ark:/99999/dd20 mint /path/to/my/mapping/file /path/to/my/csv/file
```
## Mapping file
The mapping file can currently gets 2 profile, ERC (the one by default when using ARKs) or Datacite (the one used by DOIs)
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
DataCite is a bit more complex, but here's a simple case:
```
"Smith, John",This is Data 1,Incipit,2020,Text,https://example.org
"Smith, John",This is Data 2,Incipit,2020,Text,https://example.org
"Smith, John",This is Data 3,Incipit,2020,Text,https://example.org
"Smith, John",This is Data 4,Incipit,2020,Text,https://example.org
"Smith, John",This is Data 5,Incipit,2020,Text,https://example.org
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