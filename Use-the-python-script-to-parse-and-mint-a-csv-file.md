# Python Script to mint CSV File
## Requirement
- Python 2.7
- The script file https://github.com/HEG-INCIPIT/ezid-client-tools/blob/heg/batch-register.py
- A CSV file containing datas
- A mapping file (Described below)

## The Command
```bash
python batch-register.py -c <USER> -s <SHOULDER> <OPERATION> <MAPPING> <CSV>
```
### Parameters
-c \<USER\>: User on the interface, currently, the only one usable is called **apitest**

-s \<SHOULDER\>: Adding the shoulder, example: ark:/99999/def32

\<OPERATION\>: create, mint or update

\<MAPPING\>: Path to the mapping file

\<CSV\>: Path to the CSV file

### Example
```bash
python batch-register.py -c apitest -s ark:/99999/dd20 mint /path/to/my/mapping/file /path/to/my/csv/file
```
## Mapping file
The mapping file can currently gets 2 profile, ERC (the one by default when using ARKs) or Datacite (the one used by DOIs)