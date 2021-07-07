# Added Tables And column 
> No table added

***

# Tables Used
* liveclass_batch : fetch all the batches
* liveclass_batch_mapping : fetch all the Student's id of batches
* user_detail: fetch Student details
* liveclass_student_mapping : insert students with their corresponding meeting id

***

# Models
### 	BatchMap
*  Table : 'liveclass_batch_mapping'.
### 	MeetStuMap
 * Table ‘liveclass_student_mapping’  

***

# Controller  
> Name: AddBatch

***
# AddBatch's functions 
## 1. index() 
*  This function fetch all list of all team leader and their corresponding team-member from table 

### Variable used :- 
| Variable      | Type          | data |
| ------------- | ------------- |------- |
| $query  | Array  | List of all team leader and thier details |
| $data['client'] | Array  | List of all team leader , thier details and thier  with corresponding team member and thier details |

## 2.	upadate_laeder() 
*  This function Update  data related of table team_employee_map
### Variable used :- 
| Variable      | Type          | data |
| ------------- | ------------- |------- |
| $employee_map_id | Array  | list of all team employee id  |
