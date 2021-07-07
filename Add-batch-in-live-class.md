# Added Tables And column 
> No table added

***

# Tables Used
* liveclas_weekly_meet  : fetch all the Meeting
* liveclas_weekly_meet: fetch all detials of weekly meeting
* liveclass_monthly_meet: fetch All details of monthly meeting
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
*  This function fetch all the meeting and its details .
*  This function fetch list of all batch with their corresponding students list and their details. 

### Variable used :- 
| Variable      | Type          | data   |
| ------------- | ------------- |------- |
| $data['result']  | Array  | List of all meeting |
| $data['batch'] | Array  | List of all Batches |
| $data['batchmap'] | Array  | List of all Student|

## 2.	schedule_meeting()
*  This function insert all data related to the Scheduling of meeting.

### Variable used :- 
| Variable      | Type          | data |
| ------------- | ------------- |------- |
| $studentlist  | Array  | list of all Student selected for meeting  |
