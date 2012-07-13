## Validators validation

### Input format for the validators:

Validator should read the robot command string from stdin
    
    echo answer | ./validator -vv map.file

where

  map.file is a file containing a map, in the input format described in task.pdf
 
  answer is the robot commands string, in the format described in task.pdf

### Output format for the validators:
    FINAL_SCORE
    MAP_DUMP
where 

  FINAL_SCORE is an integer, score from the map

  MAP_DUMP is the whole map after the mining (multiline), printed in the input format described in task.pdf

  Output should end with a new line.