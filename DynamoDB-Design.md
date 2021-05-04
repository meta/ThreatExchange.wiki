## Overview

DynamoDB is the primary database for the HMA system. As with any NoSQL database, the schema design affects what queries can be effectively run or at all.

## HashRecords

Of all the record types, this is the most common one.

| DB Attribute  | How it is computed |
| ------------- | --------------- |
| Partition Key | `c#{key}`    |
| Sort Key      | `s#{indicatorSource}#{descriptorId}`    |
| GSI1 Partition Key | `s#{indicatorSource}#{descriptorId}` |
| GSI1 Sort Key| `c#{key}` | 
| GSI2 Partition Key| `type#{hashingMethod}` |

	
