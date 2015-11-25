# Welcome to the ash-software_engineering-2015-group1 wiki!#
 # The first Functionality ADD TASK #
### This implementation includes the add task method which takes in the following variables about the task###
 #### task id,task_title,task_description,start_date and end_date of the task###
 
     function addtasks($taskid,$tasktitle,$taskdescp,$startdate,$enddate){
        $str_query="INSERT into task set                      task_id='$taskid',task_Title='$tasktitle',task_description='$taskdescp'
,startdate='$startdate',enddate='$enddate'";
		$result=$this->query($str_query);
        return $result;
    }