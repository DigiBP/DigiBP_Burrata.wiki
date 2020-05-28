# Integromat Scenarios of the Medical Chat Bot Service

To enable the Service Integration the Integromat service is used. This page covers the implementation and documents the structure of the different scenarios.

## Get Patient Information

<!-- blank line -->
<figure class="video_container">
  <video controls="true" allowfullscreen="true" poster="path/to/poster_image.png">
    <source src="https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/clips/wiki/Get_Patient_Information.mp4" type="video/mp4">
  </video>
</figure>
<!-- blank line -->


## Add Patient to Patient List 
<video src="https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/clips/wiki/Add_Patient_to_Patient_List.mp4" width="320" height="200" controls preload></video>  

The POST body which is sent to Integromat therefore contains the following values:
```
{
    "InsuranceNumber": insuranceNumber,
    "FirstName":firstName,
    "LastName":lastName,
    "Gender":gender,
    "Date Of Birth":dateOfBirth,
    "E-Mail":eMail,
    "Address":address
}
```
These informaton are then saved in the patient sheet in the google sheet workbook which are then used for identification, the next time the user contacts. 

## Start of the Camunda Integromat Process
The start of the process in camunda has to be triggered by a specific message 

<video src="https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/clips/wiki/Start_Process_from_Dialogflow.webmhd.webm" width="320" height="200" controls preload></video>  

The result is an HTTP POST request with a body to start the process, already providing some variables. One example for this message which is sent to start the process looks like the following one:
```
{  
	"messageName":"firstContact",  
	"processVariables":{  
	"insuranceNumber":{"value":"756.1234.5678.96", "type":"String"},  
	"fever" :{"value":"no", "type":"String"},  
	"temperature":{"value":"38", "type":"String"},  
	"fracture":{"value":"no", "type":"String"},  
	"headInjury":{"value":"no", "type":"String"},  
	"preCondition":{"value":"no", "type":"String"}, 
	"symptomps":{"value":"Cough,Fever,Breathlessness,,","type":"String"}
	}  
}
```

---

## Get Diagnosis
<video src="https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/clips/wiki/Get_Diagnosis.mp4" width="320" height="200" controls preload></video>  

---

## Determine Treatement and Inform Patient
<video src="https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/clips/wiki/Determine_Treatment.mp4" width="320" height="200" controls preload></video>  

The determination of the treatment and the information of the patient is done via an Integromat scenario checking for the advice and medication based on the previously found diagnosis and solution ID. It checks for the drugs registered for the different solutions and if there is a prescription neededn. The call therefore contains these information as well as the insurance number of the patient to identify and select the email address for information purposes. For this, the POST request looks similar to the following body example:
```
{
	"MedicalSolution":"4",
	"InsuranceNumber":"756.1234.5678.96",
	"Diagnosis": "4"
}
```

---

## Check for Proposed Appointment
<video src="https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/clips/wiki/Check_Appointment_Proposal.mp4" width="320" height="200" controls preload></video>  

The body of the POST request looks like the following:
```
{
    "appointmentDate":"16/05/2020 15:00"
}
```

The scenario then checks for possible conflicts in a Google Calendar and returns one of the following responses:
* Response if there is no conflict in scheduling the appointment at the requested time
    ```
    {
    "appointmentPossible":true
    "reason": "free"
    }
    ```
* Response if the requested time is blocked by another appointment starting or ending in the requested timeslot:
    ```
    {
    "appointmentPossible":false
    "reason": "blocked"
    }
    ```
* Response in case the requested time is outside of 08:00 and 17:00 o'clock, and therefore the business hours:
    ```
    {
    "appointmentPossible":false
    "reason": "outsideBusinessHours"
    }
    ```


## Set Appointment and inform patient
<video src="https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/clips/wiki/Set_Appointment_Inform_Patient.mp4" width="320" height="200" controls preload></video>  

The input of this scenario contains the following information:
```
{
    "insuranceNumber":insuranceNumber
    "appointmentDate":dateTime
}
```
As shown in the video above, the appointment is then scheduled in the google calendar and an e-mail is sent to the patient identified by the isnurance number.