This is a list of the resources supported by the Elexis server (currently incomplete).

List of all supported resources: 
`/fhir/metadata`

[Medication](Resources#Medication)\
[MedicationRequest](Resources#MedicationRequest)\
[Patient](Resources#Patient)

# Medication
This resource is primarily used for the identification and definition of a medication for the purposes of prescribing, dispensing, and administering a medication as well as for making statements about medication use ([FHIR](https://www.hl7.org/fhir/R4/medication.html)).
## Searching
### By GTIN
`/fhir/Medication?code=http://www.gs1.org/gtin|7680587280021`
### By Name
`/fhir/Medication?code=http://www.elexis.info/medication/name|Dafalgan`
### By ATC
`/fhir/Medication?code=http://www.whocc.no/atc|B01AF01`


# MedicationRequest
An order or request for both supply of the medication and the instructions for administration of the medication to a patient ([FHIR](https://www.hl7.org/fhir/R4/medicationrequest.html)).
## Searching
### By patient
`/fhir/MedicationRequest?patient=J2acd06d70643a76f01111`

# Patient
This Resource covers data about patients ([FHIR](https://www.hl7.org/fhir/R4/patient.html)).
## Searching
### All patients
`/fhir/Patient`
### By name
`/fhir/Patient?name=Muster`
### By birthdate
`/fhir/Patient?birthdate=1930-10-20`
### By Elexis-PID
`/fhir/Patient?identifier=www.elexis.info/patnr|1234`
### By intern ID
`/fhir/Patient/94a4c635b84d4ce3aa7eff337`

