## The Input Parameters

The input parameters for the services and their use is as follows:

### Verify_Document

If this service is used in a journey of verifications for an individual then a Person ID is used to tie the steps together for that individual.  You may also optionally submit a customer reference (which will be an alternative way to tag the verification e.g. a username).
This service requires an image (represented in full binary) that will be a captured copy of the document from the individual.  Since some documents contain multiple sides (e.g. a European ID Card) with information relevant to verification, either side can be submitted to begin with (an optional action to capture the other side will result and the document-id should be used when submitting the next side).
The service also requires a tolerance setting to be set.  This tolerance setting represents the appetite of risk the business views accepting a fraudulent document holds (and should therefore be considered carefully).  Guidance will be given during the configuration phase, to help chose the best tolerance setting; however in simple terms:

•	Default – allows the validation process to accept a degree of errors from reading the document

•	Medium – allows the validation process to accept a low degree of errors on reading some areas of the document

•	Strict – does not allow the validation process to accept reading errors


### Verify_People

If this service is used in a journey of verifications for an individual then a Person ID is used to tie the steps together for that individual.  You may also optionally submit a customer reference (which will be an alternative way to tag the verification e.g. a username).
This service has an option on whether to perform the address cleaning process.  If the address capture service hasn’t been used then we recommend that this cleanse is performed (set to on) so that success can be maximised in this verification.
The service has a number of data fields about the individual which are all optional and dependent on what checks (e.g. Electoral Register Database) and which country (e.g. UK) are being used to authenticate the individual.  We would recommend a minimum of Name, DOB and Address data fields, which are:

•	First Name

•	Middle Names

•	Last Names

•	Birth Date

•	Addresses - Current Address


Other data fields that are available and should be considered are:

•	Title

•	Gender

•	Phones

The service has document data components that can also be submitted (depending on whether the checks and/or country require them):

•	Passport

•	DrivingLicence

•	EuropeanIDDocument
		
•	AustralianMedicareDocument


### Liveness_Result

If this service is used in a journey of verifications for an individual then a Person ID is used to tie the steps together for that individual.  You may also optionally submit a customer reference (which will be an alternative way to tag the verification e.g. a username).
Since this service is simply collecting the result of a process performed by the Mobile SDK on the device used, only a timestamp and the result is required.  The result will have one of the following values:

•	Passed – meaning the liveness test successfully checked that the individual was present

•	Failed – meaning the liveness test did not indicate that the individual was present

•	Interrupted – meaning the liveness process started but was not completed fully

•	Undefined – meaning a different result to the above was reached


### Facematch

If this service is used in a journey of verifications for an individual then a Person ID is used to tie the steps together for that individual.  You may also optionally submit a customer reference (which will be an alternative way to tag the verification e.g. a username).
This service requires a document image reference, so that the face can be matched to a previously submitted document.
This service also requires an image (represented in full binary) that will be a captured selfie of the individual.

