This example is to clarify the difference between how default reduction and running reduction work. Imagine the extract from each classification produces a number from 0 to 10 and the reducer computes the average of these numbers.

## Default Reduction

| Extract ID | Extract Value | Extracts received by reducer | Reducer Store value | Operation | Reduction Output Value | Reduction Store Value |
|------------|---------------|------------------------------|---------------------|-----------|------------------------|--------------------------|
| 1 | 5 | 1 | nil | 5/1 = 5 | 5 | nil |


## Running Reduction