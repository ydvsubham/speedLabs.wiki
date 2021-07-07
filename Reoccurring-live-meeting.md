# Added Tables And column
## liveclas_weekly_meet : Weekly meeting schedule info
* This table  contains the coloumn[‘id’,'mon','tue','wed','thu','fri','sat','sun','meet_id']. 
* It contains the information about weekly meeting . 
* The day('mon','tue','wed','thu','fri','sat','sun') on which meeting is to be held will be set  to 1 and all other will be set to 0.
* The coloumn ‘meet_id’ will contains the meeting id of scheduled meeting
>1.  column['mon','tue','wed','thu','fri','sat','sun'] : int(1), default(0) 
>2.  column['id'] : int(11), primary key , auto_increment
>3.  column['meet_id'] : int(11), unique , not null, Foreign Key(primary key of live_class_meeting)   

## liveclass_monthly_meet : Monthly meeting schedule info
* 	This table  contains the coloumn[‘id’,'d1','d2','d3','d4','d5','d6','d7','d8','d9','d10','d11','d12','d13','d14','d15','d16','d17','d18','d19','d20','d21','d22','d23','d24','d25','d26','d27','d28','d29','d30','d31','meet_id']. 
*	It contains the information about monthly meeting . 
*	The day('mon''d1','d2','d3','d4','d5','d6','d7','d8','d9','d10','d11','d12','d13','d14','d15','d16','d17','d18','d19','d20','d21','d22','d23','d24','d25','d26','d27','d28','d29','d30','d31') on which meeting is to be held will be set  to 1 and all other will be set to 0.
*	The coloumn ‘meet_id’ will contains the meeting id of scheduled meeting

>1.  column['d1','d2','d3','d4','d5','d6','d7','d8','d9','d10','d11','d12','d13','d14','d15','d16','d17','d18','d19','d20','d21','d22','d23','d24','d25','d26','d27','d28','d29','d30','d31'] : int(1), default(0) 
>2.  column['id'] : int(11), primary key , auto_increment
>3.  column['meet_id'] : int(11), unique , not null, Foreign Key(primary key of live_class_meeting)   


### 	Reoccur_meet_type 
>* Contains the info about type of the meeting(one_time, daily, weekly, monthly)
>* varchar(255),not null

###	last_date  
>* contains the last date of meeting(In case of one_time meeting it will be meeting date)
>* DATE,default null,
###	Meet_live_status
>* (it is optional , table already contains the status column we can use that column in place of this column ) 
>* it will be set to 0 once meeting is expired exceed the last date.
>* int(1), not null, default(1)

***

# Tables Used
* liveclas_weekly_meet  : fetch all the Meeting
* liveclas_weekly_meet: fetch all detials of weekly meeting
* liveclass_monthly_meet: fetch All details of monthly meeting

***


# Models
### 	Mymodel 
*  It contains the 'live_class_meeting' table .
* All fetching , updating, inserting, etc related to table 'live_class_meeting' is done using this models 
### 	Monthly 
 * It contains the ‘liveclass_monthly_meet’ table 
 *  All fetching , updating, inserting, etc related to table ‘liveclass_monthly_meet’ is done using this models.
### 	Weekly 
 *  It contains the "liveclas_weekly_meet" table .
*  All fetching , updating, inserting, etc related to table "liveclas_weekly_meet" is done using this models.

***

# Controller  
> Name: Home

***
# Home's functions 
## 1. Index() 
*  This function fetch all the meeting and its details  and display them using ‘index.php’ file in view folder.

| Variable          | Type          | data                 |
| ----------------- | ------------- |--------------------- |
| $data['result']   | Array         | List of all meeting  |
| $data['category'] | Array         | List of all category |

## 2.	schedule_meeting() 
* This function insert all data related to the Scheduling of meeting  into the table 'live_class_meeting' , ‘liveclass_monthly_meet’(if meeting type is weekly) , "liveclas_weekly_meet"(if meeting type is Monthly).

| Variable      | Type          | data   |
| ------------- | ------------- |------- |
| $data | Array  | inserting to live_class_meeting table |
| $week | Array  | inserting to liveclass_weekly_meet table |
| $months | Array  | inserting to liveclas_monthly_meet table |

## 3.	index_update() 
* This function fetch all the meeting’s  details of particular meeting that needs to be updated  

| Variable      | Type          | data   |
| ------------- | ------------- |------- |
| $data | Array  | fetching to particular meeting's details |


## 4.	schedule_meeting_update(): 
* This function Updates all data of particular meeting which is already scheduled .
*	Updating  tables : 'live_class_meeting' , ‘liveclass_monthly_meet’(if meeting type is weekly) , "liveclas_weekly_meet"(if meeting type is Monthly).

| Variable      | Type          | data   |
| ------------- | ------------- |------- |
| $data | Array  | Update to live_class_meeting table |
| $week | Array  | update to liveclass_weekly_meet table |
| $months | Array  | Update to liveclas_monthly_meet table |

## 5.	student_index()
* This function fetch all the meeting and its details  and display them using ‘index.php’ file in view/student folder for a particular  user.

| Variable      | Type          | data   |
| ------------- | ------------- |------- |
| $data | Array  | fetch all list of meeting for particular student |

***