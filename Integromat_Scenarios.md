# Integromat Scenarios of the Medical Chat Bot Service

To enable the Service Integration the Integromat service is used. This page covers the implementation and documents the structure of the different scenarios. High resulution videos which can be paused in case of reproduction can be found [here](https://github.com/DigiBP/DigiBP_Burrata/tree/master/clips/wiki)

## Get Patient Information

![Integromat scenario for getting the patient information](https://github.com/DigiBP/DigiBP_Burrata/blob/master/clips/gif/Get_Patient_Information.gif)  

The information and identification of the patient is done with the Integromat scenario above. It checks the existence of the insurance number in the respective Google Sheet with all patient information and returns the Full name as a proof of the saved information.
The corresponding GET request looks like this, sending the insurance number in the URL:

`<INTEGROMAT_URL>?InsuranceNumber=${insuranceNumber}`

---

## Add Patient to Patient List 
![Integromat scenario for adding patient information to the databese](https://github.com/DigiBP/DigiBP_Burrata/blob/master/clips/gif/Add_Patient_to_Patient_List.gif)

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
In case the user already exists, the user is not stored a second time and the response contains this information.

## Start of the Camunda Integromat Process
The start of the process in camunda has to be triggered by a specific message 

![Start the camunda process triggered by a Dialogflow fulfillment ](https://github.com/DigiBP/DigiBP_Burrata/blob/master/clips/gif/Start_Process_from_Dialogflow.gif)

The result is an HTTP POST request with a body to start the process, already providing some variables. One example for this message which is sent to start the process looks like the following one:
```
{
    "messageName": "firstContact",
    "processVariables": {
        "insuranceNumber": {
            "value": "{{1.InsuranceNumber}}",
            "type": "String"
        },
        "fever": {
            "value": "no",
            "type": "String"
        },
        "temperature": {
            "value": "37",
            "type": "long"
        },
        "fracture": {
            "value": "no",
            "type": "String"
        },
        "headInjury": {
            "value": "no",
            "type": "String"
        },
        "preCondition": {
            "value": "no",
            "type": "String"
        },
        "symptoms": {
            "value": "{{1.Symptoms}}",
            "type": "String"
        },
        "dateTime": {
            "value": "nodate",
            "type": "String"
        }
    }
}
```

---

## Get Diagnosis
![Integromat scenario for getting the diagnosis](https://github.com/DigiBP/DigiBP_Burrata/blob/master/clips/gif/Get_Diagnosis.gif)

---

## Determine Treatement and Inform Patient

![Integromat scenario for determining treatment and informing the patient](https://github.com/DigiBP/DigiBP_Burrata/blob/master/clips/gif/Determine_Treatment.gif)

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
![Integromat scenario checking the appointment proposal](https://github.com/DigiBP/DigiBP_Burrata/blob/master/clips/gif/Check_Appointment_Proposal.gif)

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
![Integromat scenario actually scheduling the appointment](https://github.com/DigiBP/DigiBP_Burrata/blob/master/clips/gif/Set_Appointment_Inform_Patient.gif)

The input of this scenario contains the following information:
```
{
    "insuranceNumber":insuranceNumber
    "appointmentDate":dateTime
}
```
As shown in the video above, the appointment is then scheduled in the google calendar and an e-mail is sent to the patient identified by the isnurance number.